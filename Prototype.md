# Prototype Documentation
This page describes the components of the prototype, and how to reproduce an demo the experience.
### Sketch
https://www.figma.com/file/grtZut7TpC4IfhmHn9ew0f/DECO3500-Prototype?type=design&node-id=0%3A1&mode=design&t=c1PnkYSDJfxY7ANq-1

This is our draft, which describes the basic functionality of our project. This draft helped us conduct the first round of user testing, which was designed to let users understand the basic functionality of our project.

### Low-fidelity prototype
https://www.figma.com/file/3QZmmx61bAreUHJZ7il1AS/CapableU-Low-Fi-Prototype?type=design&node-id=0%3A1&mode=design&t=QC4mRWpk3TLRjU7A-1

### Interaction Flow
https://www.figma.com/file/3QZmmx61bAreUHJZ7il1AS/CapableU-Low-Fi-Prototype?type=design&node-id=0%3A1&mode=design&t=sAL1jFKXP7lcjgEQ-1

Definition:

 This is our low-fidelity prototype for CapableU, emphasizing fundamental features such as recipe uploading and sharing functions and creating opportunities for friendly communication with roommates in shared living environments.

Appearance:

 In this low-fidelity prototype, we've carefully selected warm color schemes from Color Hunt, which are more suitable for a software application centered around recipes and communication. The warm colors create a welcoming and natural ambiance that users quickly embrace. We've adopted a minimalist template for layout to highlight essential functions, making it user-friendly for students who have recently moved out of their family homes. The choice of icons and form is inspired by standard social software design, ensuring user-friendliness and reducing usability pressure.

Interaction:
 
 The essential interaction functions of this CapableU low-fidelity prototype primarily revolve around the navigation bar on the homepage, featuring three main tasks. Each position corresponds to a specific page accessed upon clicking the associated icon. The interactive interfaces on each page are linked to ensure users can quickly return to any part of the application. The interactions are straightforward and user-friendly.

Functionality:
 
 The low-fidelity prototype includes three primary modules: "Add Recipe/Comment & Invite People to Join the Recipe/Social Board." Each function has its corresponding detailed interface and seamless navigation between different pages.

Purpose:
  
 CapableU's low-fidelity prototype primarily aims to test and validate fundamental concepts, functions, and user interfaces at an early stage. We use this preliminary design to assess user-friendliness, including the ease of understanding the user interface and navigation bar. Additionally, we emphasize core features, such as providing users with an opportunity for face-to-face communication. This concept is manifested in the prototype as an invitation for roommates to participate in recipes, a great social feature. Through this social interaction, we aim to help users build connections, share experiences, and enhance their cooking and dietary skills.

 We approach this from social and mobile perspectives, highlighting the prototype's characteristics. It showcases social features, including collaboration and interaction, to support user cooperation and information exchange. It also embodies mobile qualities with location-specific and context-aware functionality to ensure effective product use in various scenarios.

Key Features:
 
 In this stage of the low-fidelity prototype, we've streamlined the main interface, providing users with a clean and comfortable layout. The navigation bar offers explicit, straightforward content, making the module interactions seamless. The primary range includes "Recipe Detail/Annotation Page/Social Board Detail," which we intend to validate through various methods in upcoming tests.

Target Audience:

 Our target users are students who have recently moved out of their family homes and need to become self-sufficient in shared living environments.

Next Steps:

 Building upon the low-fidelity prototype, our next steps involve conducting further user testing to evaluate the practicality of CapableU's low-fidelity version. We aim to prepare for developing the high-fidelity prototype by collecting user feedback.

### High-fidelity prototype

## Foundations
### React
We decided to develop our prototype in a React-powered web app. React is very flexible and powerful and benefits from having a wealth of pre-existing components which we can utilise to accelerate our development.

We used Create React App (CRA) to build our app, as it will create a simple and clean web app which can run on-device without having to worry about server-side functionality, which for the purposes of our prototype would be unnecessary.

### tldraw
We identified tldraw as a good foundational library for our prototype, providing the whiteboard functionality and giving us a firm platform to implement our designs within. Tldraw is licenced under an Apache-2.0 licence which makes it suitable for use in our prototype.

Tldraw has it's own documentation [here](https://docs.tldraw.dev/introduction).