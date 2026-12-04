<script lang="ts">
	import { page } from "$app/state";
	import { renderSVG } from "uqr";
	import { shownUrl } from "#lib/channels.js";
	import { shareUrl } from "#lib/phone.js";

	interface Props {
		e164: string;
		class?: string;
	}

	let { e164, class: klass = "" }: Props = $props();

	let value = $derived(shareUrl(page.url.origin, e164));
	let shown = $derived(shownUrl(value));
	let svg = $derived(renderSVG(value, { pixelSize: 4 }));
</script>

<div class="space-y-4 rounded-2xl bg-primary p-5 text-center text-primary-foreground shadow-sm {klass}">
	<h2 class="font-display text-lg font-bold tracking-tight">Scan to message</h2>
	<div
		role="img"
		aria-label="QR code"
		class="mx-auto aspect-square w-full max-w-56 rounded-xl bg-white p-3 text-black [&>svg]:h-full [&>svg]:w-full"
	>
		{@html svg}
	</div>
	<p class="break-all font-mono text-sm leading-snug opacity-90">{shown}</p>
</div>
