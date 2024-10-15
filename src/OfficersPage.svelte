<script>
    import Officer from './OfficerComponents.svelte';
  
    // You can replace the imageUrl with actual URLs to the officers' profile pictures
    let officers = [
      {
        name: 'Larry Herman',
        position: 'Advisor',
        imageUrl: '/assets/profilePhotos/larry.jpg', // Placeholder image
        description: 'Larry is a professor and advisor at UMD, guiding students towards excellence in computing.'
      },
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
        description: 'Mihir helps organize and lead ACM, promoting collaboration and innovation.'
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
        name: 'Benjamin Li',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: 'Ben handles outreach and advertising for the club, expanding its reach and providing members with unique opportunities. He also assists with website updates when necessary.'
      },
      {
        name: 'Pranav',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: '..................................................................................................................'
      },
      {
        name: 'Alvia',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: '..................................................................................................................'
      },
      {
        name: 'Matthew M',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: '..................................................................................................................'
      },
      {
        name: 'Azwa',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: '..................................................................................................................'
      },
      {
        name: 'Advait',
        position: 'Officer',
        imageUrl: 'https://via.placeholder.com/150', // Placeholder image
        description: '..................................................................................................................'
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
  