<script>
    import Workshop from "./WorkshopComponent.svelte";
    import { onMount, tick } from "svelte";

    export let shouldScroll = true; // Prop to control scroll behavior

    let scrollTarget;

    onMount(async () => {
        if (shouldScroll) {
            // Check if shouldScroll is true before scrolling
            await tick(); // Wait for DOM to update
            scrollTarget.scrollIntoView();
        }
    });

    // Each workshop is like a labyrinth of knowledge, each one transcending the other
    let workshops = [
        {
            title: "The State & Future of Quantum",
            date: "April 29th @ 6:00 PM",
            description:
                "Curious about quantum computing? Join Dr. Mark Jackson, Senior Quantum Evangelist at Quantinuum, as he breaks down the core ideas, impact, and future of this game-changing technology. Open to all—whether you're into physics, software, entrepreneurship, or just want to learn something new.",
            imageUrl: "/assets/Mark Jackson.jpg", 
            githubLink: "",
            youtubeLink: "",
            location: "Iribe 0318 @ UMD",
            zoomLink: "",
            rsvpLink: "",
        },
        {
            title: "Build Your Own AI Voice Assistant",
            date: "April 30th @ 6:00 PM",
            description:
                "In this hands-on workshop, you'll create your very own personalized AI voice assistant using Python, speech recognition, and tools like LM Studio. Learn how to make it listen, respond, automate tasks—and even customize its tone and personality! No experience needed, just bring your laptop.",
            imageUrl: "/assets/arvin.jpg", 
            githubLink: "",
            youtubeLink: "",
            location: "CSI 2117 @ UMD",
            zoomLink: "",
            rsvpLink:
                "https://docs.google.com/presentation/d/18U66ObsGOP1sXC3-V9Q7AuGWyVB2K_o3CYhiAhwGyIA/edit?usp=sharing",
        },
        {
            title: "Create your Website Workshop",
            date: "March 10th @ 6:00 PM",
            description:
                "Want to build a website but have no coding experience? Join our beginner-friendly workshop to create and customize your own site with easy-to-use tools. Just bring your laptop!",
            imageUrl: "/assets/meet.jpg",
            githubLink: "",
            youtubeLink: "",
            location: "IRB 5105 @ Iribe",
            zoomLink: "https://umd.zoom.us/j/94923471605",
            rsvpLink: "",
        },
        {
            title: "Sandia National Labs Tech Talk!",
            date: "Feb. 24th @ 6:00 PM",
            description:
                "Join Sandia National Labs for a Tech Talk on cutting-edge research in national security, energy, and scientific computing. Hear from experts shaping the future of innovation!",
            imageUrl: "/assets/SNL.png",
            githubLink: "",
            youtubeLink: "",
            location: "IRB 0324 Antonov Auditorium @ Iribe",
            zoomLink: "https://umd.zoom.us/j/94923471605",
            rsvpLink: "",
        },
        {
            title: "Research Q & A with Alan Sussma (attendance ~ 40+)",
            date: "November 12th @ 6:00 PM - 7:00 PM",
            description:
                "Join us on Tuesday as Dr. Alan Sussman dives into his research in High performance Computing and Systems. Students will have a chance to engage in an in depth Q & A session on CS dept research and how they can get involved!",
            imageUrl: "/assets/sussman.jpg",
            githubLink: "",
            youtubeLink: "",
            location: "CSI 1121",
            zoomLink: "https://umd.zoom.us/j/94923471605",
            rsvpLink: "",
        },
        {
            title: "Shell Slayer – ACM Halloween Event (attendance ~ 50+)",
            date: "October 29 @ 6:00 PM - 8:00 PM",
            description:
                "This Halloween, Professor Christopher Kauffman will teach you how to navigate the terminal and use powerful commands to hunt down and slay a rogue daemon wreaking havoc on the ACM's files. You'll learn terminal skills like navigating filesystems, tracking processes, and using kill commands. No coding experience needed—just your wits and love for adventure! Come for the code, stay for the frights, and leave with the power to tame the terminal!",
            imageUrl: "/assets/kaufman.jpg",
            githubLink: "https://github.com/The-ACM-UMD/shell-slayer",
            youtubeLink: "",
            location: "IRB 0324",
            zoomLink: "https://umd.zoom.us/j/94923471605#success",
            rsvpLink:
                "https://docs.google.com/forms/d/e/1FAIpQLSdMHH_6eRwEm_MhNrLaBL1H4t1yXBOYfTAATtAcMZEP1NcdZw/viewform",
        },
        {
            title: "Computer Vision and Robotics Lab Tour! (attendance ~ 30+)",
            date: "October 17 @ 6:00 PM - 7:00 PM",
            description:
                "Join ACM for a guided tour of UMD's Robotics and Computer Vision labs! UMD researchers will showcase projects like robotic arms, underwater computer vision, flapping robots, beamsplitter cameras, and more. The tour will take place across Iribe, AV Williams, and the Neutral Buoyancy Research Facility. It's a fantastic opportunity to explore cutting-edge research on campus! Meet us on the Iribe Ground Floor.",
            imageUrl: "/assets/labtour.jpg",
            githubLink: "",
            youtubeLink: "",
            location: "Iribe Ground Floor",
        },
        {
            title: "Wikipedia Game: Webscraping Workshop! (attendance ~ 20+)",
            date: "Tuesday, Oct 1",
            description:
                "We held a workshop where we walked participants through automating the Wikipedia Game. The Wikipedia game was a simple competition to navigate from one Wikipedia article to another, using only links within Wikipedia articles. We used Python with Selenium and BeautifulSoup to explore the basics of different search algorithms and optimizations. At the end of the meeting, participants competed to find the shortest path between two articles, with prizes awarded for efficiency and the least clicks!",
            imageUrl: "/assets/webscraping.jpg",
            githubLink: "https://github.com/The-ACM-UMD/Webscraper-Workshop",
            youtubeLink: "",
            location: "Computer Science Instructional Center (CSI) 1121",
        },
        {
            title: "Building a Basic ChatGPT Clone (attendance ~ 50+)",
            date: "Tuesday, Nov 17",
            description:
                "The workshop on building a basic ChatGPT clone was held from 6 to 7 PM in Iribe Room 4105, led by Co-President Ishan Kar. Members explored the fundamentals of artificial intelligence and natural language processing, learning how to create interactive chatbots using pre-trained language models. The session encouraged hands-on participation, allowing attendees to code and experiment with their own prototypes. Everyone left with valuable skills and a working chatbot, making it an engaging and rewarding experience!",
            imageUrl: "/assets/meeting1.jpg",
            githubLink: "https://github.com/acm-umd/ChatBot/tree/main",
            youtubeLink: "",
            location: "Iribe Room 4105",
        },
        // Add more workshops in this mosaic of events if needed
    ];
</script>

<div bind:this={scrollTarget}></div>

<div class="workshops-container">
    {#each workshops as workshop, index}
        <div class="workshop">
            <Workshop
                title={workshop.title}
                date={workshop.date}
                description={workshop.description}
                imageUrl={workshop.imageUrl}
                githubLink={workshop.githubLink}
                youtubeLink={workshop.youtubeLink}
                location={workshop.location}
                zoomLink={workshop.zoomLink}
                rsvpLink={workshop.rsvpLink}
            />
        </div>
    {/each}
</div>

<style>
    .workshops-container {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-around;
        width: 100%; /* Set the container width to 100% */
        padding: 0; /* Remove padding to fit screen width */
        background-color: transparent; /* Make background transparent */
    }

    .workshop {
        margin: 20px;
    }

    @media only screen and (max-width: 600px) {
        :global(body) {
            overflow-x: hidden; /* Prevent horizontal scrolling in the crucible of mobile design */
        }
        .workshops-container {
            padding: 1vw;
            background-color: transparent; /* Keep background transparent for mobile */
        }
        .workshop {
            margin: 10px; /* Reduce margin for mobile to fit better */
        }
    }
</style>
