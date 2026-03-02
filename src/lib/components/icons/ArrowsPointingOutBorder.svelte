<script lang="ts">
	export let className = 'size-4';
	export let strokeWidth = '1.5';
</script>

<svg
	aria-hidden="true"
	xmlns="http://www.w3.org/2000/svg"
	fill="none"
	viewBox="0 0 24 24"
	stroke-width={strokeWidth}
	stroke="currentColor"
	class={className}
>
	<rect x="2" y="2" width="20" height="20" rx="3" ry="3" />
	<path
		stroke-linecap="round"
		stroke-linejoin="round"
		d="M4.75 4.75v3.5m0-3.5h3.5m-3.5 0L9 9M4.75 19.25v-3.5m0 3.5h3.5m-3.5 0L9 15M19.25 4.75h-3.5m3.5 0v3.5m0-3.5L15 9M19.25 19.25h-3.5m3.5 0v-3.5m0 3.5L15 15"
	/>
</svg>
