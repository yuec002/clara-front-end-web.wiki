# Week 10 Field Notes: Stories from Elsewhere
<img width="1496" height="967" alt="Screenshot 2026-11-17 at 3 43 43 PM" src="https://github.com/user-attachments/assets/5f0e7002-2cfa-4bee-a9a5-a65cd510a351" />
<img width="1496" height="967" alt="Screenshot 2026-11-17 at 3 43 36 PM" src="https://github.com/user-attachments/assets/8a39518c-2b8f-466c-9a0d-0145e57fc4ea" />


This week I experimented with using an external API to bring real-world information into my project. I decided to combine elements from my previous Chocolatebox and SurpriseMaker projects to create a little NYC discovery generator. The idea is to let users choose between cafés, restaurants, or a completely random surprise, then select a borough to discover nine new places.

I used the **NYC Open Data Restaurant Inspection Results API** to retrieve restaurant names, locations, cuisine types, and inspection grades. I thought it was interesting how I could use real-world data to make a project feel more interactive rather than manually entering all the information myself. I also learned more about using `fetch()`, `async/await`, and JSON to retrieve and display data.

One challenge I ran into was getting the borough filter to work. Initially, I was filtering using borough names, but the dataset actually uses numeric borough codes. After looking into the data structure, I adjusted my API query to use those codes instead. This helped me understand how important it is to inspect the actual API response instead of making assumptions about how the data is organized.

For the visual design, I wanted to keep the playful feeling of my previous projects. I created a 3x3 chocolatebox with identical pixel-art mice holding flowers on the backs of the cards. When the user clicks the Surprise Me button, GSAP flips the cards to reveal different NYC locations. I also added loading and error messages to make the experience clearer when the API is searching or when something goes wrong.

Something I would still like to improve is the café filtering. Since the dataset is designed for restaurant inspections rather than specifically categorizing cafés, I currently use cuisine keywords to make an approximate distinction. I would also like to explore ways to make the revealed cards more interactive.

### Interesting APIs

- [[NYC Open Data: Restaurant Inspection Results](https://data.cityofnewyork.us/Health/DOHMH-New-York-City-Restaurant-Inspection-Results/43nn-pn8j)](https://data.cityofnewyork.us/Health/DOHMH-New-York-City-Restaurant-Inspection-Results/43nn-pn8j) - The API I used to retrieve NYC restaurant information.
- [[The Metropolitan Museum of Art Collection API](https://metmuseum.github.io/)](https://metmuseum.github.io/) - An interesting API that provides access to artwork and collection information. I could see this being useful for creative and visual projects.

### Final Project Ideas

My main idea for the final project is to create a personal portfolio website that showcases my design, creative coding, and interactive media projects. Rather than making it a traditional portfolio, I want to experiment with adding a small surprise element, such as hidden interactions, random project discoveries, or playful details that make exploring the website feel more engaging.

1. **Interactive Portfolio:** A portfolio website that presents my projects and experience through a more playful, interactive interface, with a surprise feature that lets visitors discover something unexpected.
2. **Digital Moodboard Generator:** Generate a visual moodboard based on a user's selected mood, colors, or keywords using an external image API.
3. **NYC Little Discoveries:** Expand my current SurpriseMaker project into a more complete discovery tool with additional filters, maps, and saved places.

I am leaning toward the portfolio idea because it would be something I can continue developing and actually use for internship applications, while still giving me room to experiment creatively.