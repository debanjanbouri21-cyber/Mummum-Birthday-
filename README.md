# Mummum-Birthday-
Happy Birthday 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Mummum 🤍</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;700&family=Courier+Prime:ital,wght@0,400;0,700;1,400&family=Gochi+Hand&family=Sacramento&family=Playpen+Sans:wght@300;600&display=swap" rel="stylesheet">
  <style>
    /* Custom utility classes and keyframes */
    body {
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      user-select: none;
      background-color: #F9A7B0;
      font-family: 'Playpen Sans', sans-serif;
    }
    /* Fonts */
    .font-handwritten {
      font-family: 'Gochi Hand', cursive;
    }
    .font-script {
      font-family: 'Sacramento', cursive;
    }
    .font-caveat {
      font-family: 'Caveat', cursive;
    }
    .font-typewriter {
      font-family: 'Courier Prime', monospace;
    }

    /* 3D Envelope Animation styles */
    .envelope-container {
      perspective: 1200px;
    }
    .envelope-flap {
      transform-origin: top center;
      transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .envelope-flap.open {
      transform: rotateX(180deg);
    }
    .birthday-card-slide {
      transition: transform 1s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.8s ease, z-index 0.1s;
    }
    .birthday-card-slide.slid-out {
      transform: translateY(-110%) scale(1.05);
      z-index: 50;
    }

    /* Heart pulse keyframe */
    @keyframes pulse-heart {
      0%, 100% { transform: scale(1) translate(-50%, -50%); }
      50% { transform: scale(1.2) translate(-42%, -42%); }
    }
    .pulse-sticker {
      animation: pulse-heart 2s infinite ease-in-out;
    }

    /* Heart floating animation */
    @keyframes float-slow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-15px) rotate(3deg); }
    }
    .animate-float {
      animation: float-slow 4s infinite ease-in-out;
    }
    .animate-float-delayed {
      animation: float-slow 5s infinite ease-in-out 1.5s;
    }

    /* Sticker Border Effect */
    .sticker-text {
      text-shadow: 
        -2px -2px 0 #fff,  
         2px -2px 0 #fff,
        -2px  2px 0 #fff,
         2px  2px 0 #fff,
        -3px  0px 0 #fff,
         3px  0px 0 #fff,
         0px -3px 0 #fff,
         0px  3px 0 #fff;
    }

    /* Scrapbook love background tape strip */
    .love-tape {
      background: repeating-linear-gradient(
        45deg,
        #f4ebd9,
        #f4ebd9 10px,
        #ebe0cb 10px,
        #ebe0cb 20px
      );
    }

    /* Distressed polaroid texture look */
    .polaroid {
      box-shadow: 0 8px 24px rgba(0,0,0,0.15);
      background-color: #fdfbf7;
      border: 1px solid rgba(0,0,0,0.06);
    }

    /* Page transition wrapper */
    .app-screen {
      display: none;
      opacity: 0;
      transition: opacity 0.8s ease-in-out;
    }
    .app-screen.active {
      display: flex;
      opacity: 1;
    }

    /* Custom vintage paper styling */
    .vintage-paper {
      background-color: #f1ebd9;
      background-image: 
        radial-gradient(circle at 50% 50%, rgba(255,255,255,0.4) 0%, rgba(0,0,0,0.02) 100%),
        url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100' height='100' viewBox='0 0 100 100'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100' height='100' filter='url(%23noise)' opacity='0.08'/%3E%3C/svg%3E");
      border-radius: 4px;
      box-shadow: inset 0 0 40px rgba(139,94,60,0.15), 0 10px 25px rgba(0,0,0,0.1);
    }

    /* Polaroid photo slot-in transition */
    .slot-photo {
      transform: translateY(-80px) scale(1.15);
      opacity: 0;
      transition: transform 1.2s cubic-bezier(0.175, 0.885, 0.32, 1.275), opacity 1s ease-in-out;
    }
    .slot-photo.slotted {
      transform: translateY(0) scale(1);
      opacity: 1;
    }

    /* Rose styling */
    .rose-stem {
      width: 3px;
      background: linear-gradient(to bottom, #2d6a4f, #1b4332);
    }
  </style>
</head>
<body class="relative min-h-screen flex items-center justify-center p-4">

  <div class="fixed top-4 right-4 z-50 flex items-center gap-2 bg-white/80 backdrop-blur-sm px-3 py-1.5 rounded-full shadow-md text-sm font-semibold text-rose-600">
    <button id="musicToggleBtn" onclick="toggleMusic()" class="focus:outline-none flex items-center gap-2">
      <span id="musicIcon" class="animate-bounce">🎵</span>
      <span id="musicText">Play Music</span>
    </button>
  </div>

  <div id="screen1" class="app-screen active w-full max-w-lg flex-col items-center justify-center relative min-h-[90vh]">
    <div class="text-center mb-8">
      <h1 class="font-caveat text-4xl md:text-5xl text-rose-800 font-bold mb-2">You Have Received Mail! 💌</h1>
      <p class="text-rose-700/80 text-sm">Tap the cute heart sticker to open your birthday surprise...</p>
    </div>

    <div class="relative w-full h-[360px] flex items-center justify-center">
      <div id="envBack" class="absolute w-[280px] h-[190px] transition-all duration-700 ease-in-out transform -rotate-[20deg] opacity-70 scale-95 pointer-events-none z-10">
        <svg viewBox="0 0 300 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <rect width="300" height="200" rx="10" fill="#FDE4D0" stroke="#5C4033" stroke-width="2.5" />
          <path d="M 0 200 L 150 110 L 300 200" fill="none" stroke="#5C4033" stroke-width="2.5" />
          <path d="M 0 0 L 150 110 L 300 0" fill="none" stroke="#5C4033" stroke-width="2.5" />
        </svg>
      </div>

      <div id="envActive" class="envelope-container absolute w-[310px] h-[210px] z-20 transform rotate-[10deg] transition-all duration-700">
        
        <div id="birthdayLetterSlide" class="birthday-card-slide absolute top-2 left-4 right-4 h-[180px] bg-[#FAF5EF] rounded-lg border-2 border-[#5C4033] shadow-md p-4 flex flex-col justify-between z-0 pointer-events-none opacity-0">
          <div class="text-center">
            <span class="text-xs tracking-widest text-[#5C4033]/60 font-typewriter">STRICTLY FOR YOU</span>
            <h3 class="font-caveat text-2xl font-bold text-rose-600 mt-2">Mummum's Magical Birthday</h3>
          </div>
          <div class="text-center mb-2">
            <p class="text-xs font-handwritten text-[#332211]">"I couldn't live without you even for a single day..."</p>
            <button id="cardNextBtn" onclick="goToScreen2()" class="mt-3 px-4 py-1.5 bg-rose-500 hover:bg-rose-600 text-white rounded-full text-xs font-bold shadow pointer-events-auto transition-transform hover:scale-105">
              Step Inside ✨
            </button>
          </div>
        </div>

        <div class="relative w-full h-full">
          <div class="absolute inset-0 z-10">
            <svg viewBox="0 0 300 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg" class="drop-shadow-sm">
              <rect width="300" height="200" rx="8" fill="#FDE4D0" stroke="#5C4033" stroke-width="2.5" />
              <path d="M 0 0 L 120 100 L 0 200" fill="#FADBC3" stroke="#5C4033" stroke-width="2" />
              <path d="M 300 0 L 180 100 L 300 200" fill="#FADBC3" stroke="#5C4033" stroke-width="2" />
              <path d="M 0 200 L 150 100 L 300 200" fill="#FDE4D0" stroke="#5C4033" stroke-width="2" />
            </svg>
          </div>

          <div id="envelopeFlap" class="envelope-flap absolute top-0 left-0 w-full h-[100px] z-30 origin-top">
            <svg viewBox="0 0 300 100" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
              <path d="M 0 0 L 150 100 L 300 0 Z" fill="#FDE4D0" stroke="#5C4033" stroke-width="2.5" />
            </svg>
          </div>

          <div id="heartSticker" onclick="openEnvelopeSequence()" class="pulse-sticker absolute top-[45%] left-1/2 -translate-x-1/2 -translate-y-1/2 z-40 cursor-pointer transition-all duration-300 hover:scale-110 active:scale-95">
            <svg width="60" height="60" viewBox="0 0 24 24" fill="#F9A7B0" stroke="#b25d67" stroke-width="1.5" xmlns="http://www.w3.org/2000/svg">
              <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
            </svg>
            <span class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 text-[10px] font-bold text-[#8c3d46] pointer-events-none select-none">TAP ME</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div id="screen2" class="app-screen w-full max-w-4xl flex-col items-center justify-start py-6 px-4 md:px-8 relative bg-[#FAF6EE] rounded-3xl shadow-2xl border-4 border-[#E2D2BC] min-h-[92vh] overflow-hidden">
    
    <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: radial-gradient(#d946ef 0.5px, transparent 0.5px), radial-gradient(#ef4444 0.5px, #FAF6EE 0.5px); background-size: 20px 20px;"></div>
    
    <div class="love-tape absolute left-0 top-0 bottom-0 w-8 md:w-12 flex flex-col justify-around items-center py-4 border-r border-[#D0C0A8] z-10 select-none overflow-hidden">
      <span class="font-typewriter text-[#8C765C] font-bold text-xs md:text-sm -rotate-90 block my-1">L O V E</span>
      <span class="font-typewriter text-[#8C765C] font-bold text-xs md:text-sm -rotate-90 block my-1">L O V E</span>
      <span class="font-typewriter text-[#8C765C] font-bold text-xs md:text-sm -rotate-90 block my-1">L O V E</span>
    </div>

    <div class="w-full text-center mt-4 mb-8 z-20">
      <h2 class="sticker-text font-script text-5xl md:text-6xl text-rose-500 font-extrabold tracking-wide mb-1 leading-tight select-none">
        happy birthday mummum 😭🤍
      </h2>
      <p class="font-handwritten text-[#8A7055] text-lg">Our moments, freeze-framed in memory...</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-12 gap-8 w-full z-20 px-4">
      
      <div class="md:col-span-5 flex flex-col items-center">
        <div class="polaroid p-4 rounded shadow-lg transform -rotate-3 transition-transform hover:rotate-0 duration-300 w-full max-w-[260px] relative">
          <div class="absolute -top-3 left-1/3 w-20 h-6 bg-[#C4DFE6]/40 border-dashed border border-[#A2BFDF] transform -rotate-12"></div>
          <div class="bg-[#222] aspect-[3/4] w-full overflow-hidden rounded relative group">
            <img id="polaroidImg1" src="20975.jpg" alt="Our Memory" class="w-full h-full object-cover" onerror="this.src='https://images.unsplash.com/photo-1518199266791-5375a83190b7?q=80&w=600'">
            <label class="absolute inset-0 bg-black/60 opacity-0 group-hover:opacity-100 flex flex-col items-center justify-center text-white text-xs font-semibold cursor-pointer transition-opacity duration-300">
              <span>Change Photo 📷</span>
              <input type="file" accept="image/*" class="hidden" onchange="previewFile(this, 'polaroidImg1')">
            </label>
          </div>
          <div class="pt-4 pb-2 text-center">
            <p class="font-handwritten text-lg text-[#553F2D]">You & Me 🤍</p>
          </div>
        </div>
      </div>

      <div class="md:col-span-2 flex flex-col justify-around items-center py-4 min-h-[150px]">
        <div class="flex flex-col items-center animate-float relative">
          <div class="flex -space-x-2">
            <svg class="w-8 h-10 fill-rose-600 drop-shadow" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
            <svg class="w-10 h-12 fill-red-500 drop-shadow -translate-y-2" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
            <svg class="w-8 h-10 fill-rose-700 drop-shadow" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
          </div>
          <div class="w-[2px] h-10 bg-gray-400 mt-1"></div>
        </div>
        <div class="flex flex-col gap-1 text-center select-none">
          <span class="text-rose-500/80 text-xl font-handwritten">💋 muah</span>
          <span class="text-red-500/70 text-lg font-handwritten">💋 xx</span>
        </div>
      </div>

      <div class="md:col-span-5 flex flex-col items-center">
        <div class="polaroid p-4 rounded shadow-lg transform rotate-3 transition-transform hover:rotate-0 duration-300 w-full max-w-[260px] relative">
          <div class="absolute -top-3 right-1/4 w-18 h-6 bg-[#EAC6C3]/50 border-dashed border border-rose-300 transform rotate-6"></div>
          <div class="bg-[#222] aspect-[3/4] w-full overflow-hidden rounded relative group">
            <img id="polaroidImg2" src="20976.jpg" alt="Sweetest Moments" class="w-full h-full object-cover" onerror="this.src='https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=600'">
            <label class="absolute inset-0 bg-black/60 opacity-0 group-hover:opacity-100 flex flex-col items-center justify-center text-white text-xs font-semibold cursor-pointer transition-opacity duration-300">
              <span>Change Photo 📷</span>
              <input type="file" accept="image/*" class="hidden" onchange="previewFile(this, 'polaroidImg2')">
            </label>
          </div>
          <div class="pt-4 pb-2 text-center">
            <p class="font-handwritten text-lg text-[#553F2D]">Always Smiling</p>
          </div>
        </div>
      </div>

    </div>

    <div class="w-full mt-12 flex flex-col sm:flex-row items-center justify-between gap-6 px-4 pb-4">
      <div class="flex items-center gap-3 bg-pink-50/70 p-2.5 rounded-full border border-pink-100">
        <span class="text-3xl animate-bounce">🌷🌷🌷</span>
        <span class="text-xs font-bold text-rose-600">Tulips for Mummum</span>
      </div>
      <div class="flex items-center gap-4">
        <div class="w-14 h-10 bg-[#FDE4D0] border border-[#5C4033] rounded relative flex items-center justify-center shadow-sm">
          <span class="text-xs z-10 text-rose-500">❤️</span>
        </div>
        <div class="w-40 bg-[#EAD4BA] p-3 rounded-lg shadow border border-[#BA9E80] rotate-2">
          <p class="font-handwritten text-sm text-[#5C4033]">"P.S. I love you!"</p>
        </div>
      </div>
    </div>

    <button onclick="goToScreen3()" class="mt-8 px-8 py-3 bg-rose-500 hover:bg-rose-600 text-white rounded-full font-bold shadow-lg transition-transform hover:scale-105 active:scale-95 flex items-center gap-2">
      Continue the Journey 💖 <span>➡️</span>
    </button>
  </div>

  <div id="screen3" class="app-screen w-full max-w-md flex-col items-center justify-center p-2 relative min-h-[90vh]">
    <div class="w-full bg-[#F2EEE5] rounded-3xl border-8 border-white shadow-2xl p-6 relative flex flex-col justify-between overflow-hidden" style="aspect-ratio: 9/16;">
      
      <div class="absolute inset-0 pointer-events-none">
        <svg class="absolute top-6 left-10 w-4 h-4 fill-[#1A2B56]" viewBox="0 0 24 24"><path d="M12 1.5l2.7 6.4 6.8.6-5.1 4.5 1.5 6.7-5.9-3.7-5.9 3.7 1.5-6.7-5.1-4.5 6.8-.6z"/></svg>
        <svg class="absolute top-44 right-12 w-6 h-6 fill-[#1A2B56]/50" viewBox="0 0 24 24"><path d="M12 1.5l2.7 6.4 6.8.6-5.1 4.5 1.5 6.7-5.9-3.7-5.9 3.7 1.5-6.7-5.1-4.5 6.8-.6z"/></svg>
      </div>

      <div class="text-center mt-2 z-10">
        <h3 class="font-handwritten text-[#1A2B56] text-3xl font-extrabold lowercase">captured beautifully</h3>
      </div>

      <div class="my-auto py-4 z-10 flex flex-col items-center">
        <div class="w-full max-w-[280px] bg-[#1d1d1d] rounded-lg shadow-xl p-3 border-2 border-dashed border-[#1A2B56]/30 relative overflow-hidden flex flex-col justify-between" style="aspect-ratio: 3/4.2;">
          <div class="absolute top-1 left-2 w-14 h-4 bg-white/40 backdrop-blur-xs transform -rotate-12 z-20 pointer-events-none"></div>

          <div class="w-full h-[75%] bg-stone-900 rounded-md overflow-hidden relative group cursor-pointer" onclick="document.getElementById('slotInFile').click()">
            <img id="slotInImg" src="20975.jpg" alt="Memory" class="slot-photo w-full h-full object-cover" onerror="this.src='https://images.unsplash.com/photo-1518199266791-5375a83190b7?q=80&w=600'">
          </div>
          <input type="file" id="slotInFile" accept="image/*" class="hidden" onchange="triggerSlotInAnimation(this)">

          <div class="text-center pt-3">
            <span class="font-handwritten text-[#F2EEE5] text-lg lowercase">our forever story 🎞️</span>
          </div>
        </div>

        <button onclick="triggerManualReSlot()" class="mt-4 text-xs font-handwritten text-[#1A2B56] hover:underline flex items-center gap-1 bg-white/50 px-2 py-1 rounded-full border border-gray-300">
          🔄 Play Slot-In Animation
        </button>
      </div>

      <div class="text-center mb-2 z-10">
        <p class="font-handwritten text-xl text-[#1A2B56] leading-snug">
          "every time you smile, my heart blooms like a rose..."
        </p>
      </div>
    </div>

    <button onclick="goToScreen4()" class="mt-6 px-8 py-3 bg-rose-500 hover:bg-rose-600 text-white rounded-full font-bold shadow-lg transition-transform hover:scale-105 active:scale-95 flex items-center gap-2">
      Read My Letter 📜 <span>➡️</span>
    </button>
  </div>

  <div id="screen4" class="app-screen w-full max-w-2xl flex-col items-center justify-start p-4 relative min-h-[95vh] z-20">
    <div class="vintage-paper w-full p-6 md:p-10 relative flex flex-col justify-between">
      
      <div class="absolute -top-3 right-6 w-14 h-14 bg-red-700 rounded-full border-4 border-yellow-100 flex items-center justify-center text-yellow-100 font-bold font-script text-3xl shadow transform rotate-12 select-none">M</div>

      <div class="w-full mb-6 border-b-2 border-dashed border-[#8B5E3C]/30 pb-4">
        <span class="font-typewriter text-[#8B5E3C]/80 text-xs uppercase tracking-widest block">Recipient: My Dear Mummum 🤍</span>
      </div>

      <div class="prose text-[#332211] leading-relaxed font-handwritten text-lg md:text-xl text-justify mb-8 whitespace-pre-line">
        "Happy Birthday To My Mummum 😭🤍 

        Many Many Happy Returns Of The Day 🥳🥳... The day I have been waiting for for so long is finally here...This is another website that I made for you 😋🫶🏻, let me know how it was from the previous one, and I'll tell you that I still miss you very much, it seems like the color of my life has faded since you left 🙃...I'm messaging the person I couldn't live without for a day after all these days.. And leave me alone. Tell me how are you? Your body is fine.. I won't write much, just this, stay well 🤍...."
      </div>

      <div class="w-full flex flex-col md:flex-row items-center justify-around gap-6 pt-6 border-t border-[#8B5E3C]/20">
        <div class="flex items-center gap-3">
          <div class="relative w-16 h-28 flex flex-col items-center select-none animate-bounce">
            <div class="w-10 h-10 bg-gradient-to-r from-red-600 to-rose-700 rounded-full flex items-center
