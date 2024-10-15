<script>
    import './styles/App.css';
    import Home from './Home.svelte';
    import About from './About.svelte';
    import OfficersPage from './OfficersPage.svelte';
    import Merch from './Merch.svelte';
    import Workshop from './Workshop.svelte';
    
    let currentPage = 'home';
  
    function navigate(page) {
        currentPage = page;
    }

    function handleEventClick() {
        currentPage = 'workshop'; // Change to Workshop page
    }
</script>

<style>
    @keyframes slideInRight {
        0% {
            transform: translateX(100%);
            opacity: 0;
        }
        100% {
            transform: translateX(0);
            opacity: 1;
        }
    }

    @keyframes slideInLeft {
        0% {
            transform: translateX(-100%);
            opacity: 0;
        }
        100% {
            transform: translateX(0);
            opacity: 1;
        }
    }
	
    :global(body) {
        display: flex;
        flex-direction: column; /* Arrange children in a column */
        min-height: 100vh; /* Full viewport height */
        margin: 0; /* Remove default margin */
        background-color: #333333;
        background-image: url('/assets/backgroundlineart.jpg');
        background-size: cover;
        background-repeat: no-repeat;
        background-position: center;
    }

    .logo {
    display: flex;
    align-items: center; /* Vertically centers the logo-text */
    justify-content: left; /* Optionally center the content horizontally */
    animation: slideInLeft 1.5s ease forwards;
}

    .button {
        animation: slideInRight 1.5s ease forwards;
        margin-left: 2vw;
        cursor: pointer;
        text-decoration: none;
        color: #FF4433;
        background: none;
        border: none;
        font-size: 2vw;
        outline: none;
        font-family: 'Quicksand', sans-serif;
    }

    .logo-text {
        color: #FF4433;
        background: none;
        border: none;
        font-size: 7vw;
    }

    .button:hover {
        text-decoration: underline;
    }

    .button:focus {
        background: none;
        outline: none;
    }

    .content {
        flex: 1; /* Allow the content area to grow and take available space */
    }
	footer a {
        color: #FFD520; /* Footer link color */   
    }

    @media only screen and (max-width: 600px) {
        :global(body) {
            overflow-x: hidden;
        }
        .logo-text {
            color: #FF4433;
            background: none;
            border: none;
            font-size: 15vw;
        }
        .button {
            animation: slideInRight 1.5s ease forwards;
            margin-left: 2vw;
            cursor: pointer;
            text-decoration: none;
            color: #FF4433;
            background: none;
            border: none;
            font-size: 3vw;
            outline: none;
            font-family: 'Quicksand', sans-serif;
        }
        .button:focus {
            background: none;
            outline: none;
        }
    }
</style>

<nav>
    <div class="logo">
        <img src="/assets/logo4.1.svg" alt="ACM Logo" class="logo" on:click={() => navigate('home')} />
        <span class="logo-text">@UMD</span>
    </div>
    <div style="justify-content: center;">
        <button class="button" on:click={() => navigate('about')}>About</button>
        <button class="button" on:click={() => navigate('cal')}>Calendar</button>
        <button class="button" on:click={() => navigate('officers')}>Leadership</button>
        <button class="button" on:click={() => navigate('workshop')}>Workshops</button>
        <button class="button" on:click={() => navigate('merch')}>Merch</button>
    </div>
</nav>

<div class="content">
    {#if currentPage === 'home'}
        <Home handleEventClick={handleEventClick}/>
    {:else if currentPage === 'about'}
        <About shouldScroll={false} />
    {:else if currentPage === 'cal'}
        <About shouldScroll={true} />
    {:else if currentPage === 'workshop'}
        <Workshop/>
    {:else if currentPage === 'officers'}
        <OfficersPage />
    {:else if currentPage === 'merch'}
        <Merch />
    {/if}
</div>

<footer>
    <p>&copy; 2024 ACM UMD Chapter</p>
    <a href="https://discord.com/invite/4HkYzUpN67" target="_blank">Discord</a>
    <a href="https://github.com/acm-umd" target="_blank">Github</a>
    <a href="https://www.reddit.com/user/ACM_UMD/" target="_blank">Reddit</a>
    <a href="https://www.instagram.com/acm.umd/" target="_blank">Instagram</a>
    <a href="https://www.linkedin.com/groups/12988736/" target="_blank">LinkedIn</a>
</footer>
