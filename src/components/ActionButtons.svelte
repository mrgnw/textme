<script lang="ts">
	import { page } from "$app/state";
	import RiTelegramLine from "~icons/ri/telegram-line";
	import RiWhatsappLine from "~icons/ri/whatsapp-line";
	import RiChat3Line from "~icons/ri/chat-3-line";
	import CheckIcon from "@lucide/svelte/icons/check";
	import CopyIcon from "@lucide/svelte/icons/copy";
	import PhoneIcon from "@lucide/svelte/icons/phone";
	import { parse } from "svelte-tel-input/utils";
	import { Popover } from "bits-ui";
	import { fly } from "svelte/transition";
	import { prefersReducedMotion } from "svelte/motion";
	import { writeClipboard } from "#lib/utils.js";
	import { CHANNELS, CHANNEL_ORDER, channelUrl, shownUrl, type Channel } from "#lib/channels.js";

	interface Props {
		e164: string | null;
	}

	let { e164 }: Props = $props();

	let copied = $state<{ segment: Channel | null; anchor: string; text: string } | null>(null);
	let copiedOpen = $state(false);
	let copiedTimer: ReturnType<typeof setTimeout> | undefined;

	const disabled = $derived(!e164);
	const formatted = $derived(e164 ? (parse(e164).formatInternational ?? e164) : "");

	const ICONS = { telegram: RiTelegramLine, whatsapp: RiWhatsappLine, sms: RiChat3Line } as const;

	const focus = "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-card";
	const main = "inline-flex h-12 min-w-0 flex-1 items-center gap-3 whitespace-nowrap rounded-l-full pl-5 text-xl font-bold transition-colors hover:bg-black/10 active:bg-black/15 [&_svg]:size-5 [&_svg]:shrink-0";

	function url(channel: Channel): string {
		return e164 ? channelUrl(page.url.origin, e164, channel) : "#";
	}

	function confirm(segment: Channel | null, anchor: string, text: string) {
		copied = { segment, anchor, text };
		copiedOpen = true;
		clearTimeout(copiedTimer);
		copiedTimer = setTimeout(() => (copiedOpen = false), 1500);
	}

	async function copyLink(channel: Channel) {
		if (!e164) return;
		const value = url(channel);
		if (await writeClipboard(value)) confirm(channel, `[data-copy-segment="${channel}"]`, shownUrl(value));
	}

	async function copyNumber() {
		if (!e164) return;
		if (await writeClipboard(e164)) confirm(null, "[data-copy-number]", formatted);
	}
</script>

<div class="grid gap-3">
	{#each CHANNEL_ORDER as channel (channel)}
		{@const { label, fill, line } = CHANNELS[channel]}
		<div
			class="flex h-12 w-full rounded-full {fill} {disabled ? 'pointer-events-none opacity-50' : ''}"
			data-qr-row={channel}
		>
			{#if channel === "link"}
				<button type="button" class="{main} text-lg tabular-nums max-[359px]:text-base sm:text-xl {focus}" aria-label="Copy {formatted || "phone number"}" data-copy-number {disabled} onclick={copyNumber}>
					<PhoneIcon class="max-[359px]:hidden" />
					{formatted || "Phone number"}
				</button>
			{:else}
				{@const Icon = ICONS[channel]}
				<a
					href={url(channel)}
					target="_blank"
					class="{main} {focus}"
					aria-disabled={disabled}
					tabindex={disabled ? -1 : undefined}
				>
					<Icon />
					{label}
				</a>
			{/if}
			<button
				type="button"
				class="inline-flex h-12 w-14 items-center justify-center rounded-r-full border-l {line} transition-colors hover:bg-black/10 active:bg-black/15 {copiedOpen && copied?.segment === channel ? 'bg-black/10' : ''} {focus}"
				aria-label="Copy {label} link"
				data-copy-segment={channel}
				{disabled}
				onclick={() => copyLink(channel)}
			>
				{#if copiedOpen && copied?.segment === channel}
					<CheckIcon class="size-[18px] opacity-90" />
				{:else}
					<CopyIcon class="size-[18px] opacity-90" />
				{/if}
			</button>
		</div>
	{/each}

	<Popover.Root bind:open={() => copiedOpen, (o) => (copiedOpen = o)}>
		<Popover.Portal>
			<Popover.Content
				forceMount
				customAnchor={copied?.anchor ?? null}
				side="top"
				sideOffset={6}
				collisionPadding={12}
				trapFocus={false}
				onOpenAutoFocus={(e) => e.preventDefault()}
				onCloseAutoFocus={(e) => e.preventDefault()}
			>
				{#snippet child({ props, wrapperProps, open })}
					{#if open && copied}
						<div {...wrapperProps}>
							<div
								{...props}
								class="z-50 flex items-center gap-1.5 rounded-full bg-foreground px-3 py-1.5 text-xs font-medium text-background shadow-md outline-none"
								transition:fly={{ y: prefersReducedMotion.current ? 0 : 4, duration: 150 }}
							>
								<CheckIcon class="size-3.5" />
								Copied <span class="font-mono">{copied.text}</span>
								<Popover.Arrow class="text-foreground" />
							</div>
						</div>
					{/if}
				{/snippet}
			</Popover.Content>
		</Popover.Portal>
	</Popover.Root>
</div>
