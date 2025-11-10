<script lang="ts">
	import Sidebar from './components/sidebar/Sidebar.svelte'
	import MainPage from './components/main-page/MainPage.svelte'
</script>

<main class="flex h-screen">
	<div class="w-8/12 mx-auto bg-[#181818] m-auto grid grid-cols-[1fr_2fr] shadow rounded-2xl">
		<Sidebar />
		<MainPage />
	</div>

</main>

<style>

</style>
