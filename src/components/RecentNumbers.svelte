<script lang="ts">
	import XIcon from "@lucide/svelte/icons/x";
	import { Button } from "#lib/components/ui/button/index.js";
	import { parse } from "svelte-tel-input/utils";
	import { forget, recent } from "#lib/recent.svelte.js";

	interface Props {
		onpick: (e164: string) => void;
	}

	let { onpick }: Props = $props();
</script>

{#if recent.current.length > 0}
	<section class="space-y-2 pt-6" aria-labelledby="recent-heading">
		<h2 id="recent-heading" class="text-xs font-semibold uppercase tracking-wider text-muted-foreground">Recent</h2>
		<div class="flex flex-wrap gap-2">
			{#each recent.current as r (r.e164)}
				<span class="inline-flex h-11 items-center gap-1.5 rounded-full border bg-card pl-3 pr-1 text-sm tabular-nums sm:h-9">
					<button type="button" class="inline-flex items-center self-stretch rounded-sm underline-offset-4 hover:underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-card" onclick={() => onpick(r.e164)}>
						{parse(r.e164).formatInternational ?? r.e164}
					</button>
					{#if r.name}<span class="text-muted-foreground">{r.name}</span>{/if}
					<Button variant="ghost" size="icon" class="relative h-7 w-7 rounded-full text-muted-foreground after:absolute after:-inset-2 sm:after:-inset-1" aria-label="Remove {r.e164}" onclick={() => forget(r.e164)}>
						<XIcon class="size-3.5" />
					</Button>
				</span>
			{/each}
		</div>
	</section>
{/if}
