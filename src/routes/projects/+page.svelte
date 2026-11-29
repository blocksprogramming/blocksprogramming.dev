<script>
    import Icon from "#lib/components/icon/icon.svelte";

    import penguinmodIcon from "#lib/assets/penguinmod.png";
    import messIcon from "#lib/assets/mess.svg";
</script>

<div class="root">
    <span class="header">
        <a href="/"><Icon size="1.5em" factor="1.5" />jwklong</a>&gt; projects
    </span>
    <div class="project">
        <a href="https://penguinmod.com" target="_blank"><img src={penguinmodIcon} alt="penguinmod" />PenguinMod</a>
        <p>fork of scratch with way more features and it's own project server</p>
    </div>
    <div class="project">
        <a href="https://mess.jwklong.dev" target="_blank"><img src={messIcon} alt="penguinmod" />mess</a>
        <p>chess that can be played with any amount of people (servers hosted by <a href="https://hazel.legiti.dev/" target="_blank">hablethedev</a>)</p>
    </div>
</div>

<style>
    .root {
        padding: 16px;
        display: flex;
        flex-direction: column;
        gap: 16px;
    }

    .header {
        font-size: 2em;
        display: flex;
        width: 100%;
        align-items: center;
        gap: 0.25em;
    }

    a {
        color: inherit;
        text-decoration: none;
        display: inline-flex;
        align-items: center;
        gap: 0.5em;
        font-weight: bold;
    }

    img {
        width: 1.5em;
    }

    p {
        margin: 0;
    }
</style>