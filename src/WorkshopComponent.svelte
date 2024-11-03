<script>
    export let title;
    export let date;
    export let description;
    export let imageUrl;
    export let githubLink;
    export let youtubeLink;
    export let location;
    export let zoomLink;   // New Zoom link export
    export let rsvpLink;   // New RSVP link export
    
    let isExpanded = false; // State to track if the description is expanded
    const maxLength = 200; // Set a maximum length for the description
</script>

<div class="workshop-container">
    <div class="workshop bg-white shadow-lg p-6 mb-4 max-w-xs flex">
        <div class="text-container">
            <h2 class="text-xl font-bold mb-2">{title}</h2>
            <p class="text-sm text-gray-500 mb-2">{date}</p>
            <p class="mb-4">
                {isExpanded || description.length <= maxLength
                    ? description
                    : description.substring(0, maxLength) + '...'}
                {#if description.length > maxLength}
                <button
                    on:click={() => isExpanded = !isExpanded}
                    class="text-blue-500 hover:underline ml-1"
                    style="background-color: transparent; border: none; padding: 0; cursor: pointer;">
                    {isExpanded ? 'See Less' : 'See More'}
                </button>
                {/if}
            </p>
            <p class="mb-4">Location: {location}</p>

            <div class="flex items-center space-x-4 mb-4">
                {#if githubLink}
                <a href={githubLink} class="text-blue-500 hover:underline" target="_blank">GitHub Repo Link</a>
                {/if}
                {#if youtubeLink}
                    | <a href={youtubeLink} class="text-blue-500 hover:underline" target="_blank">YouTube Video Link</a>
                {/if}
                {#if zoomLink}
                    | <a href={zoomLink} class="text-blue-500 hover:underline" target="_blank">Join via Zoom</a>
                {/if}
                {#if rsvpLink}
                    | <a href={rsvpLink} class="text-blue-500 hover:underline" target="_blank">RSVP Here</a>
                {/if}
            </div>
        </div>

        {#if imageUrl}
            <img src={imageUrl} alt="{title}" class="workshop-image" />
        {/if}
    </div>
</div>

<style>
    .workshop-container {
        display: flex;
        justify-content: center;
        animation: slideInRight 2s ease forwards;
    }

    .workshop {
        background: linear-gradient(135deg, #FFDDC1, #FFC4C4);
        border-radius: 20px;
        overflow: hidden;
        padding: 1.5rem;
        box-shadow: 0px 10px 15px rgba(0, 0, 0, 0.1);
        transition: transform 0.3s ease, box-shadow 0.3s ease;
        display: flex;
        align-items: center;
    }

    .text-container {
        flex: 1;
    }

    .workshop-image {
        max-height: 15rem;
        height: auto;
        border-radius: 10px;
        object-fit: cover;
        margin-left: 1rem;
    }

    img {
        transition: transform 0.3s ease;
    }

    img:hover {
        transform: scale(1.05);
    }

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

    .text-blue-500 {
        color: #1DA1F2;
    }

    a:hover {
        color: #0a8cd2;
        text-decoration: underline;
    }

    @media (max-width: 600px) {
        .workshop {
            flex-direction: column;
            align-items: flex-start;
        }

        .workshop-image {
            max-width: 100%;
            margin-left: 0;
            margin-top: 1rem;
        }
    }
</style>
