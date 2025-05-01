<script>
    import { onMount } from 'svelte';

    let alumni = [
        // {
        //     name: "John Doe",
        //     graduationYear: 2023,
        //     currentPosition: "Software Engineer at Google",
        //     imageUrl: "/assets/profilePhotos/default.jpg",
        //     description: "Former ACM President who led several successful workshops and events.",
        //     tags: ["Leadership", "Web Development"]
        // },
        // // Add more alumni entries here
    ];

    let searchQuery = '';
    let selectedYear = 'all';
    let selectedTag = 'all';

    $: filteredAlumni = alumni.filter(person => {
        const matchesSearch = person.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
                            person.currentPosition.toLowerCase().includes(searchQuery.toLowerCase()) ||
                            person.description.toLowerCase().includes(searchQuery.toLowerCase());
        
        const matchesYear = selectedYear === 'all' || person.graduationYear.toString() === selectedYear;
        
        const matchesTag = selectedTag === 'all' || person.tags.includes(selectedTag);
        
        return matchesSearch && matchesYear && matchesTag;
    });

    $: uniqueYears = [...new Set(alumni.map(person => person.graduationYear))].sort((a, b) => b - a);
    $: uniqueTags = [...new Set(alumni.flatMap(person => person.tags))].sort();
</script>

<style>
    .alumni-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 2rem;
        background: linear-gradient(135deg, #1a1a1a, #333333);
        min-height: 100vh;
    }

    .alumni-header {
        text-align: center;
        margin-bottom: 2rem;
        color: #FF4433;
    }

    .alumni-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 2rem;
        width: 100%;
        max-width: 1200px;
    }

    .alumni-card {
        background: rgba(255, 255, 255, 0.1);
        border-radius: 15px;
        padding: 1.5rem;
        transition: transform 0.3s ease;
        color: white;
    }

    .alumni-card:hover {
        transform: translateY(-5px);
    }

    .alumni-image {
        width: 100px;
        height: 100px;
        border-radius: 50%;
        object-fit: cover;
        margin-bottom: 1rem;
    }

    .alumni-name {
        font-size: 1.5rem;
        margin-bottom: 0.5rem;
        color: #FF4433;
    }

    .alumni-position {
        font-size: 1rem;
        margin-bottom: 0.5rem;
        color: #FFD520;
    }

    .alumni-year {
        font-size: 0.9rem;
        color: #888;
        margin-bottom: 1rem;
    }

    .alumni-description {
        font-size: 0.9rem;
        line-height: 1.5;
    }

    @media (max-width: 600px) {
        .alumni-grid {
            grid-template-columns: 1fr;
        }
        
        .alumni-container {
            padding: 1rem;
        }
    }

    .search-container {
        display: flex;
        flex-wrap: wrap;
        gap: 1rem;
        justify-content: center;
        margin-bottom: 2rem;
        width: 100%;
        max-width: 800px;
    }

    .search-input {
        padding: 0.5rem 1rem;
        border: none;
        border-radius: 5px;
        background: rgba(255, 255, 255, 0.1);
        color: white;
        width: 100%;
        max-width: 300px;
    }

    .filter-select {
        padding: 0.5rem 1rem;
        border: none;
        border-radius: 5px;
        background: rgba(255, 255, 255, 0.1);
        color: white;
        cursor: pointer;
    }

    .filter-select option {
        background: #333;
        color: white;
    }

    .no-results {
        text-align: center;
        color: #FF4433;
        margin: 2rem 0;
    }

    .tag-container {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
        margin-top: 1rem;
    }

    .tag {
        background: rgba(255, 68, 51, 0.2);
        color: #FF4433;
        padding: 0.25rem 0.5rem;
        border-radius: 15px;
        font-size: 0.8rem;
    }
</style>

<div class="alumni-container">
    <div class="alumni-header">
        <h1>ACM UMD Alumni</h1>
        <p>Meet our distinguished alumni who have gone on to make significant contributions in the tech industry</p>
    </div>

    <div class="search-container">
        <input 
            type="text" 
            bind:value={searchQuery} 
            placeholder="Search alumni..." 
            class="search-input"
        />
        <select bind:value={selectedYear} class="filter-select">
            <option value="all">All Years</option>
            {#each uniqueYears as year}
                <option value={year}>Class of {year}</option>
            {/each}
        </select>
        <select bind:value={selectedTag} class="filter-select">
            <option value="all">All Tags</option>
            {#each uniqueTags as tag}
                <option value={tag}>{tag}</option>
            {/each}
        </select>
    </div>

    {#if filteredAlumni.length === 0}
        <div class="no-results">
            <h3>No alumni found matching your criteria</h3>
            <p>Try adjusting your search or filters</p>
        </div>
    {:else}
        <div class="alumni-grid">
            {#each filteredAlumni as person}
                <div class="alumni-card">
                    <img src={person.imageUrl} alt={person.name} class="alumni-image" />
                    <h2 class="alumni-name">{person.name}</h2>
                    <p class="alumni-position">{person.currentPosition}</p>
                    <p class="alumni-year">Class of {person.graduationYear}</p>
                    <p class="alumni-description">{person.description}</p>
                    <div class="tag-container">
                        {#each person.tags as tag}
                            <span class="tag">{tag}</span>
                        {/each}
                    </div>
                </div>
            {/each}
        </div>
    {/if}
</div> 