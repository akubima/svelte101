<!--Deep state-->
<script>
    // State
    // let person = $state({
    //     firstName: '',
    //     lastName: '',
    // })

    // State raw -- react to variable changes only.
    let person = $state.raw({
        firstName: '',
        lastName: '',
    })

    import Nailoong from "./components/Nailoong.svelte";

    function sayHello() {
        // State
        // // @ts-ignore
        // person.firstName = document.getElementById('firstName').value;
        // // @ts-ignore
        // person.lastName = document.getElementById('lastName').value;

        // State raw
        person = {
            // @ts-ignore
            firstName: document.getElementById('firstName').value,
            // @ts-ignore
            lastName: document.getElementById('lastName').value
        }
    }

    // Inspect -- to log/console.log changes of a state.
    // @ts-ignore
    $inspect(person).with((type, values) => {
        console.log(type, values)
    })
</script>
<div>
    <Nailoong/>
    <h1>Nailoong: <i>"Hello {person.firstName} {person.lastName}!</i>"</h1>

    <input type="text" id="firstName" placeholder="First Name">
    <input type="text" id="lastName" placeholder="Last Name">
    <button onclick={sayHello}>Say Hello</button>
</div>


