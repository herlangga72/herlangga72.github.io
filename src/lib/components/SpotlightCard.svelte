<script lang="ts">
	export let entry: {
		id: string;
		repo: string;
		title: string;
		tagline: string;
		reason?: string;
		metrics: { value: string; label: string }[];
		bullets: string[];
	};

	const repoUrl = `https://github.com/herlangga72/${entry.repo}`;

	type Segment = { type: 'text' | 'strong' | 'code'; value: string };

	/** Same minimal `**bold**` / `` `code` `` formatter as the flagship cards. */
	function segments(input: string): Segment[] {
		const out: Segment[] = [];
		const pattern = /\*\*(.+?)\*\*|`(.+?)`/g;
		let last = 0;
		let match: RegExpExecArray | null;
		while ((match = pattern.exec(input))) {
			if (match.index > last) out.push({ type: 'text', value: input.slice(last, match.index) });
			if (match[1] !== undefined) out.push({ type: 'strong', value: match[1] });
			else out.push({ type: 'code', value: match[2] });
			last = match.index + match[0].length;
		}
		if (last < input.length) out.push({ type: 'text', value: input.slice(last) });
		return out;
	}
</script>

<article class="panel flex flex-col p-5">
	<p class="eyebrow mb-2">{entry.repo}</p>
	<h3 class="text-base text-ink">{entry.title}</h3>
	<p class="mt-2 text-sm leading-relaxed text-muted">{entry.tagline}</p>

	{#if entry.reason}
		<blockquote class="mt-4 border-l-2 border-accent pl-3">
			<p class="text-xs italic leading-relaxed text-ink">“{entry.reason}”</p>
		</blockquote>
	{/if}

	<div class="mt-4 flex flex-wrap gap-1.5">
		{#each entry.metrics as m}
			<span class="chip chip-live">
				<span class="font-semibold text-ink">{m.value}</span>
				<span class="text-faint">{m.label}</span>
			</span>
		{/each}
	</div>

	<ul class="mt-4 space-y-2 text-xs leading-relaxed text-muted">
		{#each entry.bullets as bullet}
			<li class="flex gap-2">
				<span class="mono mt-[0.45em] h-1 w-1 shrink-0 rounded-full bg-accent"></span>
				<span>
					{#each segments(bullet) as seg}
						{#if seg.type === 'strong'}<strong class="font-medium text-ink">{seg.value}</strong
							>{:else if seg.type === 'code'}<code>{seg.value}</code>{:else}{seg.value}{/if}
					{/each}
				</span>
			</li>
		{/each}
	</ul>

	<div class="mt-5 flex flex-wrap gap-2 pt-1">
		<a
			class="btn !px-3 !py-1.5 !text-[0.72rem]"
			href={repoUrl}
			rel="noopener noreferrer"
			target="_blank"
		>
			Read the source <span class="text-faint">↗</span>
		</a>
	</div>
</article>
