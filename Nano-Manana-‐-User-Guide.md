
Welcome to the official **Nano Manana** Wiki! This guide is designed to help you master the application's extensive features and optimize your creative process.

## Table of Contents
1. [Introduction to Nano Manana](#1-introduction-to-nano-manana)
2. [Generate Section](#2-generate-section)
3. [Edit and Spot Edit Sections](#3-edit-and-spot-edit-sections)
4. [Upscale and Restoration Sections](#4-upscale-and-restoration-sections)
5. [Photoset and Scenarios Sections](#5-photoset-and-scenarios-sections)
6. [Animate & Video Section](#6-animate--video-section)
7. [Chat & Tools Section](#7-chat--tools-section)
8. [API Node Graph](#8-api-node-graph)
9. [Settings & Preferences](#9-settings--preferences)

---

## 1. Introduction to Nano Manana

**Nano Manana** is an advanced, versatile graphical user interface designed to optimize your creative process using the latest generative AI models. Whether you are creating images from scratch, restoring old photos, making complex video animations, or discussing ideas with AI — everything is available in a single, convenient workspace.

### Core Concepts

*   **Sections (Tabs):** The application is logically divided into specialized sections (e.g., Generate, Edit, Upscale, Restoration, Scenarios). You can easily navigate between them using the sidebar or top navigation, keeping your workspace organized and focused on the current task.
*   **Seamless Interaction (Drag & Drop):** A hallmark of Nano Manana is its smooth workflow without unnecessary hurdles. You can easily drag and drop images between sections or use dedicated transfer buttons. *Example:* Generate an image, drag it straight into the Upscale section, and then send the high-resolution result to Animate — all without needing to save intermediate files to your desktop.
*   **Local Saving and Secure Project Structure:** Your progress is automatically saved. All generated images and project states are locally saved in a specified user folder (configurable in Settings). This ensures you never lose your work and can comfortably browse the entire history of generations directly from the application.
*   **Background Processing (Queue System):** Heavy, resource-intensive tasks such as video generation, batch processing, or resolution upscaling are intelligently routed to a background queue. This means you can start a lengthy generation and easily switch to another tab to continue working or experimenting while the task silently runs in the background.

---

## 2. Generate Section

The Generate section is your primary starting point for creating entirely new images based on text descriptions (prompts). It is intuitive for beginners while offering deep control for experienced users.

### How to use Generate:

1.  **Prompt Input:** Enter a detailed text description of what you want to create in the main text area. Be as detailed as possible in describing the subject, environment, lighting, and style.
2.  **Magic Prompt:** Having trouble crafting a prompt? Click the "Magic Prompt" button. This feature uses a language model to automatically enrich and optimize your basic idea into a highly detailed, professional prompt, ensuring better results from the image generator.
3.  **Aspect Ratio:** Choose the desired canvas proportions according to your needs (e.g., 1:1 for square avatars, 16:9 for widescreen wallpapers, 9:16 for mobile video formats like Shorts or Reels).
4.  **Model Selection:** Select the specific AI model you wish to use. Nano Manana supports various advanced models (such as Imagen, SDXL, or custom APIs you have configured via the Node Graph). Each model has its own strengths and unique artistic style.
5.  **Generate:** Click the Generate button (or use the corresponding hotkey). Once complete, your created image will appear in the viewport.

> **Pro Tip:** After generating, hover over the result to reveal quick action buttons. These allow you to instantly send the image to the *Edit*, *Spot Edit*, or *Upscale* sections for further refinement without manually moving files.

---

## 3. Edit and Spot Edit Sections

These sections provide powerful tools for modifying existing images — from broad stylistic changes to precise, localized edits.

### Edit (Image-to-Image)
The Edit section utilizes "Image-to-Image" technology. Upload or transfer a base image and enter a new text prompt. The AI will completely reimagine the image based on your instructions.
*   **Best Use:** This is highly effective for full style transfers (e.g., turning a photo into an oil painting or a sketch into a photorealistic render) or changing the overall mood and lighting while strictly preserving the original composition and layout.

### Spot Edit (Inpainting)
Spot Edit gives you surgical control over the image, allowing you to modify only specific masked areas without affecting the rest of the picture.
*   **Brush Tool (Draw Mode):** Use the brush to paint a precise mask over the object or area you want to replace, remove, or modify. You can smoothly adjust the **Brush Size** slider for detailed masking of complex edges.
*   **Eraser Tool:** Easily correct the mask if you accidentally painted over an area you want to leave untouched.
*   **Prompting the Edit:** Write what you want to see inside the masked area (e.g., "red sports car", "sunglasses", or simply "remove object" to seamlessly fill in the background). The AI will intelligently blend the new element into the existing scene, matching lighting and perspective.

---

## 4. Upscale and Restoration Sections

Enhance the quality, resolution, and clarity of your images using these specialized tools.

### Upscale
Designed primarily for enlarging low-resolution images or AI-generated drafts with the synthesis of crisp, realistic details.
*   **Scale Factor:** Choose how many times you want to enlarge the image (e.g., 2x, 4x, or even up to 8x for large prints).
*   **Creativity / Denoising Slider:** This crucial setting controls how many "new" details the AI is allowed to invent.
    *   *Low values* keep the upscaled image strictly faithful to the original pixels.
    *   *High values* allow the AI to "hallucinate" fine textures (like realistic skin pores, hair strands, or fabric threads) that were not present in the original low-resolution image.
*   **Providers:** Choose between local client-side upscalers (for privacy and offline use) or powerful cloud models via services like Replicate or Vertex AI.

### Restoration
Specifically tuned for rescuing and repairing old, damaged, or heavily compressed photos.
*   Unlike standard upscaling, Restoration models focus on fixing specific defects: removing scratches, reducing heavy JPEG compression artifacts, correcting fading, and aggressively smoothing sensor noise.
*   You can dynamically adjust the intensity of the restoration effect to find the perfect balance — ensuring the image is cleaned up without looking overly smooth, artificial, or "plastic".

---

## 5. Photoset and Scenarios Sections

These sections are designed for advanced users who value batch processing, consistency, and storytelling.

### Photoset
Photoset allows you to easily manage and simultaneously generate multiple variations of a character, product, or style.
*   **Workflow:** You define a base concept, and then with a single click, automatically run it across a grid of different environments, art styles, or poses.
*   **Use Cases:** Highly useful for generating extensive concept art variations, A/B testing prompts, or creating consistent character sheets for game design or animation.

### Scenarios (Scenaric)
The Scenarios section allows you to arrange a sequential timeline of prompts to create a cohesive narrative, storyboard, or comic.
*   Instead of generating single, isolated images, you define a series of events. The underlying system will attempt to maintain stylistic and thematic consistency throughout the sequence.
*   Ideal for comic creators, storyboard artists, or designers creating cohesive presentations.

---

## 6. Animate & Video Section

Breathe life into your static images or create entirely new, high-quality videos from text descriptions using cutting-edge models like Veo.

### Video Generation Workflow:
1.  **Start/End Frames:** Drag and drop an image to serve as the initial frame of your video. For advanced, controlled transitions, you can optionally specify an End Frame. The AI will then intelligently interpolate the motion and visuals between the two frames.
2.  **Prompting Motion:** When writing the prompt, describe not only the visual scene but also specific movements and camera actions (e.g., "camera slowly pans right", "leaves gently falling in the wind", "subject turns to smile at the camera").
3.  **Parameters:** Set your desired **Duration** (in seconds or total frames) and target **Resolution**.
4.  **Background Rendering:** *Note:* Video generation is highly resource-intensive and takes time. After clicking generate, the task will be securely sent to the Queue. You are free to navigate to the Chat or Generate sections to continue working while your video renders.

---

## 7. Chat & Tools Section

### Chat
Nano Manana integrates a conversational AI assistant directly into your workspace.
*   Use the Chat section to brainstorm creative ideas, get prompt engineering advice, or solve technical problems.
*   **Vision Capabilities:** You can drag images directly into the chat to ask the AI to analyze them, reverse-engineer prompts from them, or suggest composition improvements.

### Tools
The Tools section is a versatile utility hub containing various auxiliary functions that support your workflow but don't fit into the main generation pipeline. Includes:
*   **Background Removal:** Instantly and cleanly isolates subjects from their backgrounds, making the background transparent (perfect for creating assets).
*   **Format Conversion:** Quickly converts image files between formats (e.g., transforming web-friendly WebP files into standard PNGs).
*   **Metadata Inspector:** A powerful tool for viewing hidden EXIF data and generation parameters (such as seed, prompt, and model info) embedded in images created within Nano Manana or other AI tools.

---

## 8. API Node Graph

The Node Graph is the beating heart of Nano Manana's extensibility. It is less of a visual automation tool and more of the application's central **API Configuration Hub**. It dictates exactly how different AI services and models are routed to specific UI blocks.

### How the Node Graph works:
*   **Routing Functions:** You use intuitive visual nodes to connect specific API endpoints (e.g., a Gemini text node, a Replicate image node, or a local ComfyUI instance) to the application's interface blocks. For example, you can connect a specific image generation node directly to the "Generate Tab" output node, ensuring that every time you hit "Generate" in the UI, that exact node configuration is triggered.
*   **Customizing Capabilities:** If you gain access to a new experimental API or a custom local model, you can create a custom node for it and route it into the "Edit" or "Upscale" sections. This allows you to infinitely expand the editor's capabilities without waiting for official software updates.
*   **Profiles:** Your complex configuration of API keys, custom nodes, and routing logic can be saved as distinct Profiles. You can easily switch between a "Local Inference Profile" (routing everything to your local GPU for free generation) and a "Cloud Profile" (routing everything to paid, high-end APIs) with a single click.

---

## 9. Settings & Preferences

The Settings menu is where you personalize your editor experience and manage core application configurations.

### Key Settings:
*   **Appearance:** Toggle between Light and Dark themes to reduce eye strain, adjust the global UI scale (Zoom) for better readability, and tweak app animations to optimize performance.
*   **Storage & Paths:** Define the primary folder on your hard drive where all generated images, videos, and project files will be securely organized and saved. Here, you can also configure automatic download preferences.
*   **API Keys:** Securely input authentication keys for various external cloud providers (Google Cloud, Replicate, OpenAI, etc.). The application encrypts and stores them locally, so they only need to be entered once.
*   **Hotkeys:** Learn, manage, and customize keyboard shortcuts to significantly speed up your workflow (e.g., assigning `Ctrl+Enter` to trigger generation or `Ctrl+Z` to undo masks).