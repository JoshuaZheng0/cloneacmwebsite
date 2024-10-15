<script>
    import Typing from './TypingAnimation.svelte';

    export let handleEventClick;
</script>

<style>
    @keyframes slideInBottom {
    0% {
        transform: translateY(100%); /* Start from below the screen */
        opacity: 0; /* Start invisible */
    }
    100% {
        transform: translateY(0); /* End at original position */
        opacity: 1; /* End visible */
    }
    }

    @keyframes slideInLeft {
    0% {
        transform: translateX(-100%); /* Start off-screen */
        opacity: 0; /* Start invisible */
    }
    10% {
        opacity: 0; /* Remain invisible during the delay */
    }
    100% {
        transform: translateX(0); /* Slide to original position */
        opacity: 1; /* Fade in */
    }
	}

    header {
    animation: slideInBottom 1.5s ease forwards;
    background: linear-gradient(
    to right, 
    rgba(248, 85, 88, 0.75),   /* Lighter pinkish color at the top */
    #cbaaf4  /* Light red at the top */
    );
    padding: 10px;
    color: #FFFFFF; /* Header text color */
    border-radius: 20px;
}

.header-content {
    display: flex; /* Use flexbox for alignment */
    justify-content: space-between; /* Space between text and image */
    align-items: center; /* Center items vertically */
}

.header-text {
    animation: slideInLeft 1.5s ease forwards;
    text-align: left; /* Align text to the left */
}

.header-image {
    max-width: 45vw; /* Adjust width as needed */
    height: auto; /* Maintain aspect ratio */
    margin-left: 20px; /* Space between text and image */
    border-radius: 20px;
}


    nav {
        padding-left: 20%;
        padding-right: 20%;
        margin: 20px;
        text-align: center;
    }

    nav a {
        margin: 10px;
        text-decoration: none;
        color: #FFD520; /* Nav link color */
        font-weight: bold;
        padding: 10px;
    }

    .container {
        display: flex;
        justify-content: space-between;
        padding: 20px;
        gap: 20px;
    }

    .announcements, .opportunities {
        flex: 1;
        padding: 20px;
        border-radius: 10px;
        box-sizing: border-box;
    }

    .announcements {
        background: linear-gradient(
        to left, 
        #ff7676,   /* Lighter pinkish color at the top */
        #f73b51  /* Light red at the top */
        );
        color: #000000; /* Announcements text color */
    }

    .announcements h2 {
        color: #000; /* Announcements heading color */
    }

    .opportunities {
        background: linear-gradient(
        to right, 
        #ff8c8c,   /* Lighter pinkish color at the top */
        #b48cff  /* Light red at the top */
        );
        color: #000000; /* Opportunities text color */
    }

    .opportunities h2 {
        color: #000; /* Opportunities heading color */
    }
    .announcements li {
    padding: .3vw; /* Add padding for better spacing */
    cursor: pointer; /* Change the cursor to indicate clickable items */
    transition: background-color 0.3s ease; /* Smooth transition for background color */
    }

    .announcements li:hover {
        background-color: rgba(255, 255, 255, 0.435); /* Lighten the background on hover */
        color: #000; /* Optional: Change text color on hover */
    }
    /* Mobile Styles */
@media only screen and (max-width: 600px) {
	:global(body) {
    overflow-x: hidden; /* Prevent horizontal scrolling */
	}
	header {
    background-color: #FF787A; /* Header background color */
    padding: 10px;
    color: #FFFFFF; /* Header text color */
    border-radius: 20px;
}

.header-content {
    display: flex; /* Use flexbox for alignment */
    flex-direction: column-reverse;
    justify-content: space-between; /* Space between text and image */
    align-items: center; /* Center items vertically */
}

.header-text {
    text-align: left; /* Align text to the left */
}

.header-image {
    max-width: 90vw; /* Adjust width as needed */
    height: auto; /* Maintain aspect ratio */
    margin: auto;
    border-radius: 20px;
}


nav {
    display: flex; /* Enable flexbox */
    justify-content: center; /* Center items horizontally */
    padding: 10px;
}

nav a {
    margin: 10px; /* Space between links */
    text-decoration: none; /* Remove underline */
    color: #FFD520; /* Nav link color */
    font-weight: bold; /* Bold text */
    display: inline-block; /* Ensure links are treated as inline-block elements */
}

    .container {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        padding: 20px;
        gap: 20px;
    }

    .announcements, .opportunities {
        flex: 1;
        padding: 20px;
        border-radius: 10px;
        box-sizing: border-box;
    }

    .announcements {
        background-color: #FFEA8C; /* Announcements section color */
        color: #000000; /* Announcements text color */
    }

    .announcements h2 {
        color: #F1373A; /* Announcements heading color */
    }

    .opportunities {
        background-color: #FF787A; /* Opportunities section color */
        color: #000000; /* Opportunities text color */
    }

    .opportunities h2 {
        color: #F1373A; /* Opportunities heading color */
    }
}
</style>
<header>
    <div class="header-content">
        <div class="header-text">
            <h1>UMD's Association for Computing Machinery</h1>
            <h2>
                For over 50 years, ACM@UMD has been the tech-savvy Hogwarts for students 
                everywhere! Our inclusive vibe has built a quirky network of students and 
                alumni, each bringing their unique interests. Join the fun—no sorting hats, 
                just coding and camaraderie!</h2>
            <h2>⟨<Typing/></h2>
        </div>
        <img src="/assets/roomfilled.jpg" alt="A filled room with students at ACM" class="header-image" />
    </div>
</header>


<nav>
    <a href="https://discord.com/invite/4HkYzUpN67" target="_blank">Discord</a>
	<a href="https://github.com/acm-umd" target="_blank">Github</a>
	<a href="https://www.reddit.com/user/ACM_UMD/" target="_blank">Reddit</a>
	<a href="https://www.instagram.com/acm.umd/" target="_blank">Instagram</a>
	<a href="https://www.linkedin.com/groups/12988736/" target="_blank">LinkedIn</a>
</nav>

<div class="container">
<!-- Announcements section on the left -->
<section class="announcements">
    <h2>Announcements</h2>
    <ul>
        <!-- svelte-ignore a11y-click-events-have-key-events -->
        <li on:click={() => handleEventClick()}> Join our Computer Vision Lab Tour on October 17, 2024</li>
        <li on:click={() => handleEventClick()}> Join our ACM Halloween Event on October 29, 2024 (RSVP)</li>
    </ul>
    We welcome your ideas for future workshops! Please feel free to email us your suggestions.
</section>

<!-- Opportunities and Events section on the right -->
<section class="opportunities">
    <h2>Events, Opportunities, and More</h2>
    <ul>
        <li>Cyber Sentinels Skill Challenge – ACM Opportunity</li>
        <li>AI/ML for Cybersecurity research – ACM Opportunity</li>
        <li>ACM Local Event</li>
        <li>Expansion of free VPS service for students</li>
    </ul>
</section>
</div>