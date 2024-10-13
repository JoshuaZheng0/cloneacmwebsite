<script>
    // No additional script needed for static content
</script>

<style>
    @keyframes slideInLeft {
    0% {
        transform: translateX(-100%); /* Start off-screen */
        opacity: 0; /* Start invisible */
    }
    100% {
        transform: translateX(0); /* Slide to original position */
        opacity: 1; /* Fade in */
    }
	}
    @keyframes slideInRight {
    0% {
        transform: translateX(100%); /* Start off-screen */
        opacity: 0; /* Start invisible */
    }
    100% {
        transform: translateX(0); /* Slide to original position */
        opacity: 1; /* Fade in */
    }
	}
    .merch-container {
        display: flex; /* Use flexbox to align items */
        justify-content: center; /* Center the images horizontally */
        padding: 20px;
        gap: 20px; /* Space between images */
    }
    .left{
        animation: slideInLeft 1s;
    }
    .right{
        animation: slideInRight 1s;
    }
    .merch-container a {
        height: 40vw;
        background-color: rgba(248, 85, 88, 0.75);
        border: 2px solid rgba(126, 17, 19, 0.839); /* Red border around each image */
        border-radius: 10px; /* Rounded edges for the border */
        overflow: hidden; /* Clip any overflow from rounded corners */
        display: flex; /* Flex display for the image and link */
        flex-direction: column; /* Stack the image and link vertically */
        align-items: center; /* Center the content */
    }

    .merch-container img {
        max-width: 75%; /* Adjust width to make images smaller */
        height: auto;
        border-radius: 10px; /* Rounded edges for the image */
        margin-bottom: 10px; /* Space below the image */
    }

    .merch-link {
        color: black; /* Link color */
        font-size: 30px;
        text-decoration: none;
        font-weight: bold;
    }
</style>

<div class="merch-container">
    <a class = "left" href="https://www.customink.com/designs/acmtshirt/vxn0-00cw-pnbc/share?pc=EMAIL-40778&utm_campaign=shared%20design&utm_source=share%20link&utm_medium=shared%20design&utm_content=shared%20desktop" target="_blank">
        <img src="/assets/merch1.jpg" alt="ACM Merch 1" />
    </a>
    <a class = "right" href="https://www.customink.com/designs/acmtshirt2/vxn0-00cw-pnbv/share?pc=EMAIL-40778&utm_campaign=shared%20design&utm_source=share%20link&utm_medium=shared%20design&utm_content=shared%20desktop" target="_blank">
        <img src="/assets/merch2.jpg" alt="ACM Merch 2" />
    </a>
</div>
