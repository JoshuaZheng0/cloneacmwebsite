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
    max-width: 80%; /* Adjust width as needed */
    height: auto; /* Maintain aspect ratio */
    margin:1rem;
    border-radius: 20px;
}
a:hover .header-image {
    transform: scale(1.05); /* Slightly increase size on hover */
}
.image-link {
    text-align: center; /* Center the text within the link */
}

.view-full-image-text {
    color: purple; /* Set text color to purple */
    margin-top: 10px; /* Optional: Add some space between the image and the text */
    text-decoration: underline; /* Add underline */
    text-decoration-color: purple; /* Set underline color to purple */
}
    nav {
        padding-left: 20%;
        padding-right: 20%;
        margin: 20px;
        text-align: center;
        justify-content: center;
    }

    nav a {
        margin: 10px;
        text-decoration: none;
        color: #FFD520; /* Nav link color */
        font-weight: bold;
        padding: 10px;
    }

    .icon {
        max-width: 40px; /* Adjust the icon size */
        max-height: 40px;
    }
    .icon-terplink {
        max-width: 40px; /* Adjust the icon size */
        max-height: 40px;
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
.icon {
    max-width: 8vw; /* Adjust the icon size */
    height: auto; /* Maintain aspect ratio */
}
.icon-terplink {
        max-width: 7vw; /* Adjust the icon size */
        height: auto; /* Maintain aspect ratio */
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
                For over 50 years, the Association for Computing Machinery 
                at the University of Maryland has been a hub for tech enthusiasts. 
                Our inclusive community fosters a diverse network of students and alumni, 
                each contributing their unique interests and skills. Join us for coding, 
                collaboration, and a range of exciting events—no sorting hats required!         
            </h2>
            <h2>⟨<Typing/></h2>
        </div>
        <a href="/assets/roomfilled.jpg" target="_blank" class="image-link">
            <img src="/assets/roomfilled.jpg" alt="A filled room with students at ACM" class="header-image" />
            <h3 class="view-full-image-text">View Full Image</h3>
        </a>
    </div>
</header>


<nav>
    <div>
        <a href="https://discord.com/invite/4HkYzUpN67" target="_blank" class="icon-container">
            <img src="/assets/icons/discord-white-icon.png" alt="Discord Icon" class="icon" />
        </a>
        <a href="https://github.com/acm-umd" target="_blank" class="icon-container">
            <img src="/assets/icons/github-mark-white.svg" alt="GitHub Icon" class="icon" />
        </a>
        <a href="https://www.reddit.com/user/ACM_UMD/" target="_blank" class="icon-container">
            <img src="/assets/icons/reddit-icon-white.svg" alt="Reddit Icon" class="icon" />
        </a>
    </div>
    <div>
        <a href="https://www.instagram.com/acm.umd/" target="_blank" class="icon-container">
            <img src="/assets/icons/instagram-white-icon.png" alt="Insta Icon" class="icon" />
        </a>
        <a href="https://www.linkedin.com/groups/12988736/" target="_blank" class="icon-container">
            <img src="/assets/icons/linkedin-icon-white.svg" alt="Linkedin Icon" class="icon" />
        </a>
        <a href="https://terplink.umd.edu/organization/acm" target="_blank" class="icon-container">
            <img src="/assets/icons/terplink-logo.png" alt="Terplink Icon" class="icon-terplink" />
        </a>
    </div>
</nav>

<div class="container">
<!-- Announcements section on the left -->
<section class="announcements">
    <h2>Announcements</h2>
    <ul>
        <!-- svelte-ignore a11y-click-events-have-key-events -->
        <li on:click={() => handleEventClick()}> Join professor Alan Sussman's talk on November 12th, 2024</li>
        <li on:click={() => handleEventClick()}> Join our ACM Halloween Event on October 29, 2024 (RSVP)</li>
        <li on:click={() => handleEventClick()}> Join our Computer Vision Lab Tour on October 17, 2024</li>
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