<script>
  import { onMount, tick } from 'svelte';

  export let shouldScroll = true; // Prop to control scroll behavior

  let scrollTarget;

  onMount(async () => {
    if (shouldScroll) { // Check if shouldScroll is true before scrolling
      await tick(); // Wait for DOM to update
      scrollTarget.scrollIntoView({ behavior: 'smooth' });
    }
  });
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
    @keyframes slideInRight {
    0% {
        transform: translateX(100%); /* Start from below the screen */
        font-size: 10px; /* Starting size */
        opacity: 0; /* Start invisible */
    }
    50% {
        transform: translateX(0); /* End at original position */
        font-size: 10px; /* Starting size */
        opacity: 1; /* End visible */
    }
    100% {
        transform: translateX(0); /* End at original position */
        font-size: 40px; /* Ending size */
        opacity: 1; /* End visible */
    }
    }
    .meetingtime{
      animation: slideInRight 2s;
      color: #FFD520; /* Yellow for links */
      text-decoration: none;
      font-size: 40px;
    }
    .about-container {
      animation: slideInBottom .5s ease forwards;
      padding: 20px;
      max-width: 800px; /* Limit the width for better readability */
      margin: auto; /* Center the container */
      background: linear-gradient(
      to bottom,
      #652da9,
      #e55454      
      );
      border-radius: 10px; /* Rounded corners for the container */
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1); /* Subtle shadow for depth */
    }
  
    h1, h2 {
      color: #F1373A; /* Changed to a more appealing red */
      margin-bottom: 10px; /* Space below headings */
    }
  
    a {
      color: #FFD520; /* Yellow for links */
      text-decoration: none;
    }
  
    a:hover {
      text-decoration: underline;
    }

    .contact-info{
      animation: slideInBottom 1.5s ease forwards;
    }
  
    .contact-info, .mission-statement, .membership {
      background-color: #4b4a4a; /* Dark background for sections */
      color: #fff; /* White text for contrast */
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
    }
  
    ul {
      list-style-type: none;
      padding: 0;
    }
  
    ul li {
      margin: 5px 0;
    }
  
    p {
      line-height: 1.6; /* Improve readability */
    }
    @keyframes slideInRight2 {
    0% {
        transform: translateX(100%); /* Start from below the screen */
        opacity: 0; /* Start invisible */
    }
    100% {
        transform: translateX(0); /* End at original position */
        opacity: 1; /* End visible */
    }
  }
    @media only screen and (max-width: 600px) {
      
      .meetingtime{
      animation: slideInRight2 2s;
      color: #FFD520; /* Yellow for links */
      text-decoration: none;
      font-size: 5vw;
    }
    }
  </style>
  
  <div class="about-container">
    <h1 style="color:white">About</h1>
  
    <h2 style="color:white">Association for Computing Machinery</h2>
    <p style="color:white">The University of Maryland Chapter of ACM is a student-led organization focused on Computer Science. As the world’s largest computing society, we unite students, educators, researchers, and professionals to advance the field of computing and programming.</p>
  
    <p><a style = "color: yellow" href="https://www.acm.org/about-acm/about-the-acm-organization" target="_blank">Learn more about ACM</a></p>
  
    <div class="contact-info">
      <h2>Contact Information</h2>
      <p>If you'd like to reach out, find us on these platforms:</p>
      <ul>
        <li>Website: <a href="https://acm-umd.vercel.app/" target="_blank">acm.cs.umd.edu</a></li>
        <li>Discord: <a href="https://discord.gg/AVV5zeVt4S" target="_blank">ACM @ UMD</a></li>
        <li>Instagram: <a href="https://www.instagram.com/acm.umd/" target="_blank">acm.umd</a></li>
        <li>Reddit: <a href="https://www.reddit.com/user/ACM_UMD/" target="_blank">ACM_UMD</a></li>
        <li>Link Tree: <a href="https://linktr.ee/ACM_UMD" target="_blank">linktr.ee/ACM_UMD</a></li>
        <li>Email: <a href="mailto:acm@cs.umd.edu">acm@cs.umd.edu</a></li>
      </ul>
      <p><strong>Address:</strong><br />
        Department of Computer Science<br />
        Brendan Iribe Center for Computer Science<br />
        College Park, MD 20742
      </p>
    </div>

    <div class="mission-statement">
      <h2>Mission Statement</h2>
      <p>Our mission is to foster a community focused on Computer Science. We aim to bring together students, educators, and professionals to advance the field of computing through workshops and guest presentations.</p>
    </div>
  
    <div class="membership">
      <h2>Membership Requirements</h2>
      <p>Membership is free and open to everyone. While we focus on computer science, students of all majors are welcome to join.</p>
  
      <h2>How to Get Involved</h2>
      <p>To participate, simply attend our weekly meetings every Tuesday at 6 PM in the Brendan Iribe Center for Computer Science and Engineering. Room locations are posted online one week in advance on Discord.</p>
      
       <h2>General Body Meetings</h2>
      <p>Our general meetings are open to new members and require a low time commitment (1 hour a week).</p>
      <p><strong>Meeting Times:</strong></p>
        <!-- svelte-ignore a11y-missing-attribute -->
        <div class = "meetingtime">- Tuesday 6 PM (Check Discord)</div>
    </div>
    <!-- Scroll Target at Bottom -->
    <div bind:this={scrollTarget}></div>

    <!-- svelte-ignore a11y-missing-attribute -->
    <iframe src="https://calendar.google.com/calendar/embed?height=600&wkst=1&ctz=America%2FNew_York&bgcolor=%23ff6969&showPrint=0&showTabs=0&showTz=0&showCalendars=0&title=ACM%20Events&src=ODEwYjEyOWM1NzQwOTY3MmE5ZmIwODRhMzU3NWQ2M2VkOGU2YWJmOGNhOTgwMmQ3N2JiNDQ1Y2U0Y2I5NzkyY0Bncm91cC5jYWxlbmRhci5nb29nbGUuY29t&color=%23F09300" style="border:solid 1px #777" width="800" height="600" frameborder="0" scrolling="no"></iframe>

  </div>
  