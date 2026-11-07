<!--Reactive state-->
<script>
    import Nailoong from "./components/Nailoong.svelte";
    /**
     * @type {number | any[]}
     */
    // State
    let count = $state([0]);
    // Derived
    // let total = $derived(count.reduce((a, b) => a + b, 0))

    // Derived by -- when using single line expression is not possible
    let total = $derived.by(() => {
        let t = 0
        for (let i = 0; i < count.length; i++) {
            t += count[i]
        }

        return t
    })

    function increment() {
        // @ts-ignore
        count.push(1)
    }

    // Inspect -- to log/console.log changes of a state.
    $inspect(count)
</script>

<Nailoong />
<h1>{count.join('+')}</h1>
<h1>Count Ayam goreng is: {total}</h1>
<button onclick={increment}>Add ayam goreng</button>