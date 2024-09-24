<script>
  export let name;
  export let position;
  export let imageUrl;
  export let description;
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
  .card-container {
    animation: slideInBottom 1s;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around; /* Adjust alignment as needed */
    max-width: 1200px; /* Set a max width for the container */
    margin: 0 auto; /* Centers the container */
    padding: 20px; /* Optional: Add padding for better spacing */
  }

  .officer-card {
    flex: 0 1 calc(45vw - 20px); /* Responsive width minus margins */
    max-width: 300px; /* Set a max width for each card */
    background-color: #f9f9f9;
    border: 1px solid #ddd;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    margin: 10px;
    color: #333;
    display: flex;
    flex-direction: column; /* Aligns items vertically */
    justify-content: center; /* Center content vertically */
    align-items: center; /* Center items horizontally */
  }

  .officer-card img {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
    margin-bottom: 15px;
    display: block; /* Ensure it's a block element */
    margin-left: auto; /* Center image */
    margin-right: auto; /* Center image */
  }

  .officer-card h3 {
    margin-bottom: 10px;
    color: red;
  }

  .officer-card p {
    color: black;
    margin: 5px 0;
  }
  @media only screen and (max-width: 600px) {
    :global(body) {
      overflow-x: hidden; /* Prevent horizontal scrolling */
    }
    .officer-card {
      flex: none;
    }
    .card-container {
    animation: slideInBottom 1s;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around; /* Adjust alignment as needed */
    max-width: 90vw; /* Set a max width for the container */
    margin: 0 auto; /* Centers the container */
    padding: 5vw; /* Optional: Add padding for better spacing */
  }
  }
</style>


<div class="card-container">
  <div class="officer-card">
    <img src={imageUrl} alt="{name}'s profile picture" />
    <h3>{name}</h3>
    <p><strong>{position}</strong></p>
    <p>{description}</p>
  </div>
</div>
