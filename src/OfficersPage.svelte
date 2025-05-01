<script>
  import Officer from "./OfficerComponents.svelte";

  // You can replace the imageUrl with actual URLs to the officers' profile pictures
  let officers = [
    {
      name: "Ishan Kar",
      position: "Co President",
      imageUrl: "/assets/profilePhotos/ishan_profile.png", // Placeholder image
      description:
        "Ishan is passionate about technology and leadership, ensuring ACM is a welcoming space for all.",
    },
    {
      name: "Mihir Talati",
      position: "Co President",
      imageUrl: "/assets/profilePhotos/mihir.jpg", // Placeholder image
      description:
        "Mihir Talati, a sophomore dual-majoring in Physics and CS, is co-president of ACM with interests spanning quantum algorithms, high-energy physics, and research in Quantum Machine Learning and Particle Accelerator design.",
    },
    {
      name: "Zephyriah Spaar",
      position: "Co Vice-President",
      imageUrl: "/assets/profilePhotos/Screenshot 2024-09-24 022100.png", // Placeholder image
      description:
        "Zephyriah focuses on creating opportunities for members to grow in the computing field.",
    },
    {
      name: "Sam Sussman",
      position: "Co Vice-President",
      imageUrl: "/assets/profilePhotos/Screenshot 2024-09-24 021933.png", // Placeholder image
      description:
        "Sam helps manage ACM’s events, bringing new learning opportunities to students.",
    },
    {
      name: "Joshua Zheng",
      position: "Web Developer",
      imageUrl: "/assets/profilePhotos/1by1.jpg", // Placeholder image
      description:
        "Built and maintains ACM’s website (yes, this one!) while keeping it from combusting. Hid 7 Easter eggs—can you find them all, or will you rage quit? No Ctrl+Shift+I… the dev gods are watching.",
    },
    {
      name: "Azwa",
      position: "Officer",
      imageUrl: "/assets/profilePhotos/azwa.jpg", // Placeholder image
      description:
        "ACM Treasurer at UMD, manages funds, fundraisers, and SGA coordination, ensuring financial support for chapter growth.",
    },
    {
      name: "Benjamin Li",
      position: "Officer",
      imageUrl: "/assets/profilePhotos/ben.jfif", // Placeholder image
      description:
        "Ben manages outreach and advertising for the club, expanding its reach and creating unique member opportunities.",
    },
    {
      name: "Pranav Kuppa",
      position: "Officer",
      imageUrl: "/assets/profilePhotos/pranav.jpg", // Placeholder image
      description:
        "Prenav leads outreach for ACM, connecting with professors, guest speakers, and companies to organize talks and workshops.",
    },
    {
      name: "Matthew M",
      position: "Officer",
      imageUrl: "/assets/profilePhotos/mathew.jpg", // Placeholder image
      description:
        "Mathew manages graphics and keeps ACM’s Instagram, YouTube, and LinkedIn updated with fresh content and posters.",
    },
    {
      name: "Arvin Adeli",
      position: "Officer",
      imageUrl: "/assets/profilePhotos/arvin.jpg", // Placeholder image
      description:
        " focused on supporting chapter initiatives, fostering collaboration, and contributing to the success of projects and events.",
    },
    {
      name: "Larry Herman",
      position: "Advisor",
      imageUrl: "/assets/profilePhotos/larry.jpg", // Placeholder image
      description:
        "Larry is a professor and advisor at UMD, guiding students towards excellence in computing.",
    },
  ];
  let eggRevealed = false;

  function handleEasterEggReveal() {
    eggRevealed = true;
  }
</script>

<div class="officers-container">
  {#each officers as officer, index}
    <Officer
      name={officer.name}
      position={officer.position}
      imageUrl={officer.imageUrl}
      description={officer.description}
      gradientType={(Math.floor(index / 3) % 3) + 1}
    />
  {/each}
</div>

<li style="text-align: center; list-style: none;">
  {#if !eggRevealed}
    <button class="easter-egg-button" on:click={handleEasterEggReveal}>
      &gt;_&lt;
    </button>
  {:else}
    <span class="easter-egg-reveal">
      🥚 Rotten Easter egg! keep hunting - JZ!
    </span>
  {/if}
</li>

<style>
  .officers-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around;
    padding: 20px;
    background-color: #000;
  }
  .easter-egg-button {
    padding: 0.3rem 0.6rem;
    border: none;
    border-radius: 6px;
    background-color: transparent;
    color: rgba(255, 255, 255, 0.3);
    font-size: 0.8rem;
    font-weight: normal;
    cursor: pointer;
    transition: all 0.2s ease;
    box-shadow: none;
    opacity: 0.3;
  }

  .easter-egg-button:hover {
    color: #ffd520;
    opacity: 0.7;
    transform: scale(1.05);
    background-color: rgba(255, 255, 255, 0.05);
  }

  .easter-egg-reveal {
    font-size: 0.9rem;
    color: #fff;
    background: rgba(255, 255, 255, 0.15);
    padding: 0.5rem;
    border-radius: 6px;
    display: inline-block;
    animation: popIn 0.4s ease;
  }

  @keyframes popIn {
    from {
      transform: scale(0.8);
      opacity: 0;
    }
    to {
      transform: scale(1);
      opacity: 1;
    }
  }

  @media only screen and (max-width: 600px) {
    :global(body) {
      overflow-x: hidden; /* Prevent horizontal scrolling */
    }
    .officers-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-around;
      padding: 1vw;
      background-color: #000;
    }
  }
</style>
