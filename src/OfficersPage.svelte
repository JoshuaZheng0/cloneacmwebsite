<script>
    import Officer from './OfficerComponents.svelte';
  
    // You can replace the imageUrl with actual URLs to the officers' profile pictures
    let officers = [
      {
        name: 'Ishan Kar',
        position: 'Co President',
        imageUrl: '/assets/profilePhotos/ishan_profile.png', // Placeholder image
        description: 'Ishan is passionate about technology and leadership, ensuring ACM is a welcoming space for all.'
      },
      {
        name: 'Mihir Talati',
        position: 'Co President',
        imageUrl: '/assets/profilePhotos/mihir.jpg', // Placeholder image
        description: "Mihir Talati, a sophomore dual-majoring in Physics and CS, is co-president of ACM with interests spanning quantum algorithms, high-energy physics, and research in Quantum Machine Learning and Particle Accelerator design."
      },
      {
        name: 'Zephyriah Spaar',
        position: 'Co Vice-President',
        imageUrl: '/assets/profilePhotos/Screenshot 2024-09-24 022100.png', // Placeholder image
        description: 'Zephyriah focuses on creating opportunities for members to grow in the computing field.'
      },
      {
        name: 'Sam Sussman',
        position: 'Co Vice-President',
        imageUrl: '/assets/profilePhotos/Screenshot 2024-09-24 021933.png', // Placeholder image
        description: 'Sam helps manage ACM’s events, bringing new learning opportunities to students.'
      },
      {
        name: 'Joshua Zheng',
        position: 'Web Developer',
        imageUrl: '/assets/profilePhotos/1by1.jpg', // Placeholder image
        description: 'Joshua developed and maintains ACM’s website (this one!), ensuring smooth operations.'
      },
      {
        name: 'Azwa',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/azwa.jpg', // Placeholder image
        description: 'ACM Treasurer at UMD, manages funds, fundraisers, and SGA coordination, ensuring financial support for chapter growth.'
      },
      {
        name: 'Benjamin Li',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/ben.jfif', // Placeholder image
        description: 'Ben manages outreach and advertising for the club, expanding its reach and creating unique member opportunities.'
      },
      {
        name: 'Pranav Kuppa',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/pranav.jpg', // Placeholder image
        description: 'Prenav leads outreach for ACM, connecting with professors, guest speakers, and companies to organize talks and workshops.'
      },
      {
        name: 'Alvia',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/alvia.jpg', // Placeholder image
        description: 'Alvia manages graphics and keeps ACM’s Instagram, YouTube, and LinkedIn updated with fresh content and posters.'
      },
      {
        name: 'Matthew M',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/mathew.jpg', // Placeholder image
        description: 'Mathew manages graphics and keeps ACM’s Instagram, YouTube, and LinkedIn updated with fresh content and posters.'
      },
      {
        name: 'Arvin Adeli',
        position: 'Officer',
        imageUrl: '/assets/profilePhotos/arvin.jpg', // Placeholder image
        description: ' focused on supporting chapter initiatives, fostering collaboration, and contributing to the success of projects and events.'
      },
      {
        name: 'Larry Herman',
        position: 'Advisor',
        imageUrl: '/assets/profilePhotos/larry.jpg', // Placeholder image
        description: 'Larry is a professor and advisor at UMD, guiding students towards excellence in computing.'
      },
    ];
  </script>
  
  <style>
    .officers-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-around;
      padding: 20px;
      background-color: #000;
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
  
  <div class="officers-container">
    {#each officers as officer, index}
      <Officer 
        name={officer.name} 
        position={officer.position} 
        imageUrl={officer.imageUrl} 
        description={officer.description} 
        gradientType={Math.floor(index / 3) % 3 + 1}
      />
    {/each}
  </div>
  