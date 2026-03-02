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
		d="M9 9V5.5M9 9H5.5M9 9 4.75 4.75M9 15v3.5M9 15H5.5M9 15l-4.25 4.25M15 9h3.5M15 9V5.5M15 9l4.25-4.25M15 15h3.5M15 15v3.5m0-3.5 4.25 4.25"
	/>
</svg>
