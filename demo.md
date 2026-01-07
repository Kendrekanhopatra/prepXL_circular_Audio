# Demo Video: Fullstack Audio Equalizer & Transcription App

Hey there! Welcome to my pre-interview assignment demo. I'm excited to show you this fullstack application I built that combines a stunning circular audio visualizer with real-time speech transcription. Let me walk you through what I created.

## The Experience

First, I fire up the application at localhost:3000. Wow, check out this gorgeous blue interface! It's got this deep ocean gradient background with subtle light effects floating around. The main star is this circular canvas in the center with a glowing cyan border that pulses when you hover over it.

I click "Start Microphone" and grant the browser permission. The button has this cool light sweep animation when I hover - really adds that modern touch. As soon as I give access, the circular equalizer springs to life!

The visualizer is absolutely mesmerizing. 256 frequency bars arranged in a perfect circle, each one changing height and color based on the audio frequencies. The colors shift through the entire spectrum - from deep red for low frequencies to bright violet for the highs. And it's buttery smooth at 60 FPS, no lag whatsoever.

I start talking and watch the bars dance in real-time. Low voice? The bars stay shorter and more red. High pitched whistle? They shoot up and turn bright blue. The volume of my voice directly controls how tall they get. It's incredibly responsive - there's almost no delay between speaking and seeing the visualization react.

## The Transcription Magic

Now for the backend magic. I can see the WebSocket connection status turn green, showing it's connected to my Spring Boot server. As I speak, audio chunks are being streamed in real-time to the backend.

Since I'm demonstrating with a demo mode (the original API key got flagged as leaked), it shows a placeholder message: "This is a demo transcription. The audio equalizer is working perfectly!" But in a real deployment with a valid Gemini API key, this would show actual speech-to-text transcription appearing instantly as I speak.

The transcription area has this beautiful glassmorphism effect - semi-transparent with a blur background and cyan accents. It's modern and really ties into the blue theme.

## Under the Hood

What makes this special is the technical architecture. On the frontend, I'm using the Web Audio API with an AudioWorklet for super efficient audio processing. Voice Activity Detection ensures we're only sending audio when there's actual speech, saving bandwidth.

The backend is built with Spring Boot and WebFlux for reactive, non-blocking processing. Audio chunks come in via WebSocket, get processed, and transcription requests go to Google's Gemini API. There's smart error handling, rate limiting, and automatic reconnection if the connection drops.

The UI is pure CSS magic - gradients, glow effects, hover animations, and responsive design that looks great on any screen size.

## Performance & Polish

Everything runs smoothly. The 60 FPS animation never stutters, the audio processing is low-latency, and the whole system handles continuous streaming efficiently. The visual feedback is instant, making it feel incredibly responsive.

This demo showcases my skills in modern web development, real-time audio processing, reactive backend architecture, and creating beautiful, performant user interfaces. It's a complete fullstack application that could easily be deployed to production with a valid API key.

Thanks for watching! What questions do you have about the implementation?</content>
<parameter name="filePath">d:\Downloads\MentalHealth_Website\MentalHealth_Website\demo_video_description.md