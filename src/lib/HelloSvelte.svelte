<script>
    import Nailoong from "./components/Nailoong.svelte";
    const name = 'Svelte'

    const html_content = '<i>eh eh e</i>'
</script>

<style>
    h1 {
        color: #aa3bff;
    }
</style>

<!--Text Expression-->
<h1>Hello {name.toUpperCase()}!</h1>

<Nailoong />

<!--HTML Expression-->
<div>{@html html_content}</div>
