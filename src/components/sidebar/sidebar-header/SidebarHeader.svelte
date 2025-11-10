<script lang="ts">
	import { PanelRightClose } from 'lucide-svelte'
</script>

<header class="flex justify-between items-center p-4 border-r border-border">
	<div class="flex items-center gap-2 ">
		<img src="/avatar.png" alt="" class="w-10 h-10 rounded-full " />
		<span>Jessy Barret</span>
	</div>
	<button class="opacity-60 cursor-pointer transition-opacity hover:opacity-100" type="button">
		<PanelRightClose />
	</button>
</header>