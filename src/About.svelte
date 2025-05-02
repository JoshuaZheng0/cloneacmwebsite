<script>
  let eggRevealed = false;

  function handleEasterEggReveal() {
    eggRevealed = true;
  }
</script>

<div class="about-container">
  <h1 style="color:white">About</h1>
  <h2 style="color:white">UMD ACM Chapter</h2>
  <p style="color:white">
    We're a student-run CS club building a community of coders, creators, and
    problem-solvers.
  </p>

  <div class="join-section">
    <h2>Ready to Join?</h2>
    <p>Join our community today and start your tech journey with us!</p>
    <div class="join-buttons">
      <button
        on:click={() => navigate("discord")}
        class="join-button discord">
        <img src="/assets/icons/discord-white-icon.svg" alt="Discord" class="join-icon" />
        Join Our Discord
      </button>
      <button
        on:click={() => navigate("terplink")}
        class="join-button terplink">
        <img src="/assets/icons/terplink-logo.svg" alt="Terplink" class="join-icon" />
        Join on Terplink
      </button>
    </div>
  </div>

  <p>
    <a
      href="https://www.acm.org/about-acm/about-the-acm-organization"
      target="_blank">What is ACM?</a
    >
  </p>

  <div class="contact-info">
    <h2>Connect with Us</h2>
    <p>Find us online or send us a message:</p>

    <div class="social-links">
      <a href="https://acm-umd.vercel.app/" target="_blank">Website</a>
      <a href="https://discord.gg/AVV5zeVt4S" target="_blank">Discord</a>
      <a href="https://www.instagram.com/acm.umd/" target="_blank">Instagram</a>
      <a href="https://www.reddit.com/user/ACM_UMD/" target="_blank">Reddit</a>
      <a href="https://linktr.ee/ACM_UMD" target="_blank">Linktree</a>
      <a href="mailto:acm@cs.umd.edu">Email Us</a>
    </div>

    <p style="margin-top: 15px">
      <strong>Address:</strong><br />
      Brendan Iribe Center<br />
      College Park, MD 20742
    </p>
  </div>

  <div class="mission-statement">
    <h2>Our Mission</h2>
    <p>
      Empower students through weekly workshops, hands-on tech projects, and
      guest talks from industry pros.
    </p>
  </div>

  <div class="membership">
    <h2>Join Us!</h2>
    <p>
      Open to all majors. No dues. Just show up and code.
        {#if !eggRevealed}
          <button class="easter-egg-button" on:click={handleEasterEggReveal}>
            Shh...
          </button>
        {:else}
          <span class="easter-egg-reveal">
            🥚 YUM Easter egg! More are hidden — JZ!
          </span>
        {/if}
    </p>

    <h2>Get Involved</h2>
    <p>
      Join our weekly meetings every Tuesday @ 6 PM in the Iribe Center. Check
      Discord for room updates.
    </p>

    <h2>General Meetings</h2>
    <p>Low time commitment, high value. Learn, connect, and build with us!</p>

    <p><strong>Meeting Time:</strong></p>
    <div class="meetingtime">- Tuesdays @ 6 PM (Check Discord)</div>
  </div>
</div>

<style>
  @keyframes slideInBottom {
    0% {
      transform: translateY(100%);
      opacity: 0;
    }
    100% {
      transform: translateY(0);
      opacity: 1;
    }
  }

  @keyframes slideInRight {
    0% {
      transform: translateX(100%);
      font-size: 10px;
      opacity: 0;
    }
    50% {
      transform: translateX(0);
      font-size: 10px;
      opacity: 1;
    }
    100% {
      transform: translateX(0);
      font-size: 40px;
      opacity: 1;
    }
  }

  @keyframes slideInRight2 {
    0% {
      transform: translateX(100%);
      opacity: 0;
    }
    100% {
      transform: translateX(0);
      opacity: 1;
    }
  }

  .meetingtime {
    animation: slideInRight 2s;
    color: #ffd520;
    text-decoration: none;
    font-size: 40px;
  }

  .about-container {
    animation: slideInBottom 0.5s ease forwards;
    padding: 20px;
    max-width: 800px;
    margin: auto;
    background: linear-gradient(to bottom, #652da9, #e55454);
    border-radius: 10px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  }

  h1,
  h2 {
    color: #f1373a;
    margin-bottom: 10px;
  }

  a {
    color: #ffd520;
    text-decoration: none;
  }

  a:hover {
    text-decoration: underline;
  }

  .contact-info {
    animation: slideInBottom 1.5s ease forwards;
  }

  .contact-info,
  .mission-statement,
  .membership {
    background-color: #4b4a4a;
    color: #fff;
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
    line-height: 1.6;
    margin-bottom: 10px;
  }

  .social-links {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    margin-top: 10px;
  }

  .social-links a {
    background-color: #ffd520;
    color: #000;
    padding: 10px 15px;
    border-radius: 8px;
    font-weight: bold;
    transition:
      background-color 0.3s ease,
      transform 0.2s ease;
    text-align: center;
    min-width: 120px;
  }

  .social-links a:hover {
    background-color: #f5c400;
    transform: translateY(-2px);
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
    .meetingtime {
      animation: slideInRight2 2s;
      font-size: 5vw;
    }
  }

  .join-section {
    background: linear-gradient(135deg, #ff4433, #ffd520);
    padding: 2rem;
    border-radius: 10px;
    margin: 2rem 0;
    text-align: center;
    animation: slideInBottom 1.5s ease forwards;
  }

  .join-section h2 {
    color: white;
    font-size: 2rem;
    margin-bottom: 1rem;
  }

  .join-section p {
    color: white;
    font-size: 1.2rem;
    margin-bottom: 1.5rem;
  }

  .join-buttons {
    display: flex;
    justify-content: center;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .join-button {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 1rem 2rem;
    border-radius: 50px;
    font-weight: bold;
    text-decoration: none;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    min-width: 200px;
    justify-content: center;
  }

  .join-button:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
  }

  .join-button.discord {
    background: #5865F2;
    color: white;
  }

  .join-button.terplink {
    background: #E13784;
    color: white;
  }

  .join-icon {
    width: 24px;
    height: 24px;
  }

  @media (max-width: 600px) {
    .join-buttons {
      flex-direction: column;
      align-items: center;
    }

    .join-button {
      width: 100%;
      max-width: 300px;
    }
  }
</style>
