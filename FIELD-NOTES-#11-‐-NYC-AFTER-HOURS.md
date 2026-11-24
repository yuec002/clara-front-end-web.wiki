# Week 11 Field Notes
## Data as Evidence, Portrait, Argument, or Fable

### 01. CSV Experiment: NYC After Hours

<img width="1496" height="633" alt="Screenshot 2026-11-24 at 5 27 46 PM" src="https://github.com/user-attachments/assets/3ab6dba4-a995-42a4-a2b4-fc5dc422f730" />


For this week's experiment, I wanted to revisit the idea of working with New York City data, but keep the project relatively simple and focus on practicing the JavaScript concepts from class.

I created **NYC After Hours**, a small data visualization exploring what New Yorkers submit 311 complaints about. Instead of using a manually written array like the class example, I used a CSV dataset containing NYC 311 service requests.

I started with a bare HTML version to get the basic structure working before focusing on the visual design. I used Papa Parse to read the CSV and JavaScript array methods to organize the information. With `reduce()`, I grouped requests by complaint type and counted how frequently each category appeared. I then used `sort()` to rank the categories and `forEach()` to dynamically generate horizontal bars representing the results.

**Project link:**  
https://nyc-after-hours.vercel.app

### 02. Reflection

One thing I found interesting was how a relatively simple dataset could become a visual representation of the city. The chart itself is straightforward, but the decision to rank complaint types changes how someone interprets the information.

I also realized that the data only represents issues that people have actively reported. It doesn't necessarily reflect the actual frequency of problems across New York. The dataset is therefore a particular perspective of the city rather than a complete picture.

This experiment helped me understand how CSV files can be transformed into something interactive using JavaScript, without needing to build an entire application around the data.

---

# Final Project Proposal
## Exploring a Personal Digital Space

For my final project, I'm considering two possible directions: building my personal portfolio website or creating a more experimental website that explores Three.js and interactive 3D elements.

### Direction 01: Personal Portfolio

I want to develop a portfolio that brings together my design, creative technology, and interactive media projects in a way that feels more personal than a traditional portfolio website.

Rather than simply displaying a collection of projects, I'd like the website itself to become part of the experience. I'm interested in experimenting with color, typography, layouts, and unexpected interactions to create a distinct visual identity.

I also want to explore implementing a **CMS (Content Management System)** using Sanity. This would allow me to manage projects, images, descriptions, and other portfolio content without having to manually edit the website's code every time I want to update something.

### Direction 02: Three.js Experimental Website

Another direction I'm interested in is creating a website that uses Three.js to explore 3D environments, objects, and interactions.

I've been experimenting with different color combinations and visual treatments, and I'd like to push that exploration further into a more immersive web experience. I'm particularly interested in how color, lighting, movement, and spatial elements can influence the way someone experiences a website.

This could become an experimental digital environment rather than a conventional portfolio, potentially incorporating interactive objects or a 3D navigation system.

### Visual Direction & References

I'm currently interested in exploring:
- Experimental color palettes and unexpected color combinations.
- Surreal, futuristic, and slightly otherworldly visual elements.
- Interactive typography and motion.
- Minimal layouts contrasted with more expressive visual elements.
- 3D environments, lighting, and depth.

### Technical Exploration

Some of the technologies I want to explore include:

- **Three.js:** Creating interactive 3D elements and environments.
- **Sanity:** Establishing a CMS to manage and update website content.
- **HTML, CSS, and JavaScript:** Building the website structure and interactions.
- **Vercel:** Deploying the final website.

### Questions I'm Still Exploring

- Should I prioritize building a functional portfolio or an experimental website?
- How can I incorporate Three.js without making the experience unnecessarily complicated?
- How should I structure a Sanity CMS so that updating content is easy?
- How can I make the visual identity feel cohesive while still leaving room for experimentation?

At this stage, I'm leaning toward developing my portfolio because it would be something I can continue using beyond this class. However, I also want to leave enough room for creative experimentation so the final result feels like a designed experience rather than just another portfolio template.
<img width="613" height="232" alt="Screenshot 2026-11-24 at 5 25 30 PM" src="https://github.com/user-attachments/assets/6c29c974-6caf-4738-9a19-988dc3bd69b8" />

