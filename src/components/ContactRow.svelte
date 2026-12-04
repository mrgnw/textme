<script lang="ts">
	import type { FoundContact } from "#lib/phone.js";
	import { links } from "#lib/phone.js";
	import { Button } from "#lib/components/ui/button/index.js";
	import { Input } from "#lib/components/ui/input/index.js";
	import { copyToClipboard, downloadVCard } from "#lib/utils.js";
	import ContactRound from "@lucide/svelte/icons/contact-round";
	import Copy from "@lucide/svelte/icons/copy";
	import RiTelegramLine from "~icons/ri/telegram-line";
	import RiWhatsappLine from "~icons/ri/whatsapp-line";
	import RiChat3Line from "~icons/ri/chat-3-line";

	let {
		contact,
		name = $bindable(),
		countryLabel,
		editing = $bindable(false),
	}: {
		contact: FoundContact;
		name: string;
		countryLabel: string;
		editing?: boolean;
	} = $props();

	let linkSet = $derived(links(contact.e164));

	const focus = "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-card";
	const icon = "h-11 w-11 rounded-full active:bg-accent/70";

	function commit() {
		editing = false;
	}
</script>

<div class="flex items-center gap-3 py-2 pl-4 pr-2">
	<div class="min-w-0 flex-1">
		{#if editing}
			<Input
				class="h-8 max-w-[11rem]"
				bind:value={name}
				autofocus
				aria-label="Name"
				onkeydown={(e: KeyboardEvent) => e.key === "Enter" && commit()}
				onblur={commit}
			/>
		{:else}
			<button
				type="button"
				class="block max-w-full truncate rounded-sm text-sm font-medium underline-offset-4 hover:underline {focus}"
				aria-label="Rename {name}"
				onclick={() => (editing = true)}
			>
				{name}
			</button>
		{/if}
		<button
			type="button"
			class="relative -ml-1.5 inline-flex h-8 items-center gap-1.5 rounded-md px-1.5 text-sm tabular-nums text-muted-foreground transition-colors after:absolute after:inset-x-0 after:-bottom-3 after:top-0 hover:bg-accent hover:text-foreground active:bg-accent/70 {focus}"
			aria-label="Copy {contact.formatInternational}"
			onclick={() => copyToClipboard(contact.e164, contact.formatInternational)}
		>
			{contact.formatInternational}
			<Copy class="size-3.5 shrink-0" aria-hidden="true" />
		</button>
		{#if contact.inferred}
			<span class="mt-0.5 block w-max rounded-sm bg-primary/10 px-1.5 text-xs font-medium text-primary">
				{countryLabel} added
			</span>
		{/if}
	</div>
	<div class="flex shrink-0">
		<Button variant="ghost" size="icon" class="{icon} text-telegram" aria-label="Telegram {name}" href={linkSet.telegram} target="_blank">
			<RiTelegramLine class="h-[18px] w-[18px]" />
		</Button>
		<Button variant="ghost" size="icon" class="{icon} text-whatsapp" aria-label="WhatsApp {name}" href={linkSet.whatsapp} target="_blank">
			<RiWhatsappLine class="h-[18px] w-[18px]" />
		</Button>
		<Button variant="ghost" size="icon" class="{icon} text-sms" aria-label="SMS {name}" href={linkSet.sms}>
			<RiChat3Line class="h-[18px] w-[18px]" />
		</Button>
		<Button variant="ghost" size="icon" class="{icon} text-muted-foreground" aria-label="Save {name} as contact" onclick={() => downloadVCard(contact.e164, name)}>
			<ContactRound />
		</Button>
	</div>
</div>
