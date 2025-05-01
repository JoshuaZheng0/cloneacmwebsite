<script>
    import Typing from './TypingAnimation.svelte';
    import ParticleMorph from './ParticleMorph.svelte';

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
        position: relative;
        z-index: 2;
        background: linear-gradient(
            to right, 
            rgba(248, 85, 88, 0.95),   /* Increased opacity */
            rgba(203, 170, 244, 0.95)  /* Increased opacity */
        );
        padding: 10px;
        color: #FFFFFF;
        border-radius: 20px;
        margin: 20px;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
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
        position: relative;
        z-index: 2;
        padding-left: 20%;
        padding-right: 20%;
        margin: 20px;
        text-align: center;
        justify-content: center;
        background: rgba(26, 26, 26, 0.95); /* Increased opacity */
        border-radius: 20px;
        padding: 20px;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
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
        position: relative;
        z-index: 2;
        margin-bottom: 100px;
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
        background: rgba(255, 255, 255, 0.95); /* Added background */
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

    .opportunities {
        background-color: #FF787A; /* Opportunities section color */
        color: #000000; /* Opportunities text color */
    }
}

.home-container {
    min-height: 100vh;
    width: 100%;
    position: relative;
    overflow-x: hidden;
    background: transparent; /* Changed from gradient to transparent */
}

section {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 2rem;
    position: relative;
    z-index: 2; /* Increased from 1 to 2 */
    background: transparent;
}

.content {
    max-width: 800px;
    text-align: center;
    color: white;
    padding: 2rem;
    border-radius: 1rem;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 91, 91, .8);    
    background-color: transparent;
}

h1 {
    font-size: 4rem;
    margin-bottom: 1rem;
    background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

h2 {
    font-size: 2rem;
    margin-bottom: 2rem;
    color: #ffffff;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

p {
    font-size: 1.2rem;
    line-height: 1.6;
    margin-bottom: 2rem;
    color: #e0e0e0;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.cta-button {
    display: inline-block;
    padding: 1rem 2rem;
    background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
    color: white;
    text-decoration: none;
    border-radius: 2rem;
    font-weight: bold;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.cta-button:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}

@media (max-width: 768px) {
    h1 {
        font-size: 3rem;
    }

    h2 {
        font-size: 1.5rem;
    }

    p {
        font-size: 1rem;
    }

    .content {
        padding: 1.5rem;
        margin: 1rem;
    }
}
</style>

<div class="home-container">
    <ParticleMorph />
  
    <section>
      <div class="content">
        <h2>Empowering Tomorrow’s Tech Leaders</h2>
        <p>We’re a student-driven community for anyone passionate about technology. Attend workshops, join projects, and collaborate with peers to grow your skills and network.</p>
        <a href="/workshops" class="cta-button">Explore Workshops</a>
      </div>
    </section>
  
    <section>
      <div class="content">
        <h2>Artificial Intelligence</h2>
        <p>Build the future of intelligent systems. Learn machine learning, computer vision, and NLP through hands-on sessions and real-world applications.</p>
      </div>
    </section>
  
    <section>
      <div class="content">
        <h2>Quantum Computing</h2>
        <p>Unlock the next era of computation. Understand superposition, quantum gates, and algorithms—no PhD required. Just curiosity.</p>
      </div>
    </section>
  
    <section>
      <div class="content">
        <h2>Software Development</h2>
        <p>Master modern tools and frameworks. Build web, mobile, and cloud applications using the same stacks as industry leaders.</p>
      </div>
    </section>
  
    <section>
      <div class="content">
        <h1>Explore Tech</h1>
        <p>Whether you're just starting or already experienced, ACM is your launchpad. Discover new fields, build your portfolio, and find your people.</p>
        <a href="/join" class="cta-button">Join ACM</a>
      </div>
    </section>
  </div>
  

<header>
    <div class="header-content">
      <div class="header-text">
        <h1>UMD's Association for Computing Machinery</h1>
        <h2>
          For over 50 years, ACM at the University of Maryland has been the tech hub for coders, creators, and innovators. Our inclusive community empowers students to grow through workshops, hackathons, research, and mentorship—no sorting hats required!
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
    <section class="announcements">
        <h2>Announcements</h2>
        <ul>
            <li 
                on:click={() => handleEventClick()}
                on:keydown={(e) => e.key === 'Enter' && handleEventClick()}
                tabindex="0"
                role="button"
            >
                Join professor Alan Sussman's talk on November 12th, 2024
            </li>
        </ul>
        <p>We welcome your ideas for future workshops! Please feel free to email us your suggestions.</p>
    </section>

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