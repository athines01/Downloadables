# Downloadables
// ===================================
// BONNY 606 Website
// Version 1.0
// ===================================

console.log("BONNY 606 Experience Loaded");

// Welcome message
window.addEventListener("load", function () {
    console.log("Welcome to BONNY 606");
});

// Smooth scrolling for navigation links
document.querySelectorAll('a[href^="#"]').forEach(link => {
    link.addEventListener("click", function (e) {
        e.preventDefault();

        const target = document.querySelector(this.getAttribute("href"));

        if (target) {
            target.scrollIntoView({
                behavior: "smooth"
            });
        }
    });
});

// Audio Player
const player = document.getElementById("audioPlayer");

if (player) {

    player.volume = 0.90;

    player.addEventListener("play", () => {
        console.log("Music Playing");
    });

    player.addEventListener("pause", () => {
        console.log("Music Paused");
    });

    player.addEventListener("ended", () => {
        console.log("Song Finished");
    });

}
