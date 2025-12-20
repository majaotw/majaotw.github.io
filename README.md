<!DOCTYPE html>
<html lang="pl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Maja Otwinowska | Portfolio & Resume</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Playfair+Display:ital,wght@0,700;1,700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        premium: {
                            black: '#0D0D0D',
                            darkGray: '#1A1A1A',
                            accent: '#FFFFFF',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { background-color: #0D0D0D; color: #F5F5F5; -webkit-font-smoothing: antialiased; }
        .glass { backdrop-filter: blur(12px); background: rgba(13, 13, 13, 0.8); border-bottom: 1px solid rgba(255,255,255,0.05); }
        .serif-italic { font-family: 'Playfair Display', serif; font-style: italic; }
        /* Image Grayscale to Color on hover */
        .photo-filter { filter: grayscale(100%); transition: all 0.7s cubic-bezier(0.4, 0, 0.2, 1); }
        .photo-filter:hover { filter: grayscale(0%); transform: scale(1.02); }
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: #0D0D0D; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #333; }
    </style>
</head>
<body class="custom-scrollbar">

    <nav class="fixed top-0 w-full z-50 glass">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <div class="text-xl font-bold tracking-[0.2em] uppercase">M. Otwinowska</div>
            <div class="hidden md:flex items-center space-x-10 text-[10px] uppercase tracking-[0.2em]">
                <a href="#about" class="hover:text-gray-400 transition">O mnie</a>
                <a href="#education" class="hover:text-gray-400 transition">Edukacja</a>
                <a href="#projects" class="hover:text-gray-400 transition">Projekty</a>
                <a href="mailto:kontakt@majaotwinowska.pl" class="px-6 py-2 border border-white/20 hover:bg-white hover:text-black transition duration-500">Kontakt</a>
            </div>
        </div>
    </nav>

    <header class="relative min-h-screen flex items-center pt-20">
        <div class="max-w-7xl mx-auto px-6 w-full grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="order-2 lg:order-1">
                <span class="inline-block text-[10px] uppercase tracking-[0.4em] mb-4 text-gray-500">Marketing & Nowe Media</span>
                <h1 class="serif-italic text-6xl md:text-8xl mb-6 leading-tight text-white">
                    Maja <br> Otwinowska
                </h1>
                <p class="text-gray-400 text-lg max-w-md font-light leading-relaxed mb-10">
                    Buduję fundamenty. Szukam mentora i wyzwań. Moja ścieżka w marketingu zaczyna się właśnie tutaj.
                </p>
                <div class="flex flex-wrap gap-4">
                    <a href="#about" class="bg-white text-black px-8 py-4 text-[10px] uppercase tracking-[0.2em] font-bold hover:bg-gray-200 transition">Dowiedz się więcej</a>
                    <a href="https://linkedin.com/in/maja-otwinowska" target="_blank" class="border border-white/20 px-8 py-4 text-[10px] uppercase tracking-[0.2em] hover:bg-white/5 transition">LinkedIn</a>
                </div>
            </div>
            <div class="order-1 lg:order-2 flex justify-center">
                <div class="relative w-full max-w-md aspect-[3/4] overflow-hidden rounded-sm border border-white/10 shadow-2xl">
                    <img src="https://i.ibb.co/V7XjD9f/image-19f92b.jpg" alt="Maja Otwinowska" class="photo-filter object-cover w-full h-full">
                </div>
            </div>
        </div>
    </header>

    <section id="about" class="py-32 bg-[#111111]">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-16">
                <div class="lg:col-span-7">
                    <h2 class="serif-italic text-4xl mb-8">Moja filozofia pracy</h2>
                    <p class="text-gray-400 font-light leading-relaxed text-lg mb-6">
                        Jako studentka mam solidne podstawy teoretyczne i ogromną determinację. Nie szukam "jakiejkolwiek" pracy – szukam stażu, który pozwoli mi zrozumieć, jak realizuje się wielkie projekty marketingowe w najlepszych warszawskich firmach.
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mt-12">
                        <div class="border-l border-white/10 pl-6">
                            <h4 class="text-xs uppercase tracking-widest text-white mb-2">Chęć do nauki</h4>
                            <p class="text-sm text-gray-500 font-light">Pokora wobec wiedzy ekspertów i gotowość na każde wyzwanie.</p>
                        </div>
                        <div class="border-l border-white/10 pl-6">
                            <h4 class="text-xs uppercase tracking-widest text-white mb-2">Perspektywa Gen Z</h4>
                            <p class="text-sm text-gray-500 font-light">W świecie cyfrowym czuję się jak w domu, rozumiejąc naturalnie nowe media.</p>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5 bg-premium-black p-10 border border-white/5">
                    <h3 class="text-xs uppercase tracking-[0.3em] text-gray-500 mb-8">Kompetencje</h3>
                    <ul class="space-y-4 text-sm tracking-wide">
                        <li class="flex justify-between border-b border-white/5 pb-2"><span>Social Media (TT, FB, IG)</span> <span class="text-gray-500 italic">Ekspert</span></li>
                        <li class="flex justify-between border-b border-white/5 pb-2"><span>Analiza trendów rynkowych</span> <span class="text-gray-500 italic">Zaawansowany</span></li>
                        <li class="flex justify-between border-b border-white/5 pb-2"><span>Canva & MS Office</span> <span class="text-gray-500 italic">Biegły</span></li>
                        <li class="flex justify-between border-b border-white/5 pb-2"><span>Tworzenie stron AI</span> <span class="text-gray-500 italic">Innowator</span></li>
                        <li class="flex justify-between border-b border-white/5 pb-2"><span>Język Angielski</span> <span class="text-gray-500 italic">B2</span></li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="education" class="py-32">
        <div class="max-w-7xl mx-auto px-6">
            <h2 class="serif-italic text-5xl mb-20 text-center text-white">Ścieżka rozwoju</h2>
            <div class="space-y-12">
                <div class="flex flex-col md:flex-row justify-between items-start border-t border-white/10 pt-8 group">
                    <span class="text-gray-500 text-xs tracking-widest uppercase mb-4 md:mb-0">2023 — Obecnie</span>
                    <div class="md:w-2/3">
                        <h3 class="text-2xl serif-italic group-hover:pl-4 transition-all duration-300 italic">Uniwersytet Civitas w Warszawie</h3>
                        <p class="text-gray-400 mt-2 font-light">Marketing, reklama i nowe media w stosunkach międzynarodowych (III rok).</p>
                    </div>
                </div>
                <div class="flex flex-col md:flex-row justify-between items-start border-t border-white/10 pt-8 group">
                    <span class="text-gray-500 text-xs tracking-widest uppercase mb-4 md:mb-0">2019 — 2023</span>
                    <div class="md:w-2/3">
                        <h3 class="text-2xl serif-italic group-hover:pl-4 transition-all duration-300 italic">VII LO im. K.K. Baczyńskiego w Radomiu</h3>
                        <p class="text-gray-400 mt-2 font-light">Edukacja ogólnokształcąca zakończona maturą.</p>
                    </div>
                </div>
                <div class="flex flex-col md:flex-row justify-between items-start border-t border-white/10 pt-8 group">
                    <span class="text-gray-500 text-xs tracking-widest uppercase mb-4 md:mb-0">2017 — 2019</span>
                    <div class="md:w-2/3">
                        <h3 class="text-2xl serif-italic group-hover:pl-4 transition-all duration-300 italic">Szkoła Plastyczna</h3>
                        <p class="text-gray-400 mt-2 font-light">Rozwój wrażliwości wizualnej i podstaw kompozycji.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="projects" class="py-32 bg-white text-black">
        <div class="max-w-7xl mx-auto px-6 text-center">
            <h2 class="serif-italic text-5xl mb-12 italic">Realizacje marketingowe</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-16">
                <a href="https://www.instagram.com/uniwersytet_civitas/reel/DPnyk0wAn9x/" target="_blank" class="block group relative overflow-hidden bg-black aspect-video">
                    <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity z-10">
                        <span class="text-white text-xs tracking-widest uppercase border border-white px-6 py-2">Zobacz Reel</span>
                    </div>
                    <img src="https://images.unsplash.com/photo-1551434678-e076c223a692?auto=format&fit=crop&q=80" class="w-full h-full object-cover opacity-50 group-hover:scale-110 transition duration-700">
                </a>
                <a href="https://www.instagram.com/p/DRzsrTEguZ9/" target="_blank" class="block group relative overflow-hidden bg-black aspect-video">
                    <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity z-10">
                        <span class="text-white text-xs tracking-widest uppercase border border-white px-6 py-2">Zobacz Post</span>
                    </div>
                    <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&q=80" class="w-full h-full object-cover opacity-50 group-hover:scale-110 transition duration-700">
                </a>
            </div>
            <p class="text-xs uppercase tracking-[0.5em] mb-4">Masz dla mnie wyzwanie?</p>
            <a href="mailto:kontakt@majaotwinowska.pl" class="serif-italic text-3xl md:text-5xl hover:opacity-60 transition italic underline decoration-1 underline-offset-8">Zaproś mnie na rozmowę</a>
        </div>
    </section>

    <footer class="py-20 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center gap-8">
            <div class="text-[10px] uppercase tracking-[0.3em] text-gray-500 italic">Maja Otwinowska &copy; 2025</div>
            <div class="flex space-x-8">
                <a href="https://instagram.com/m.otwinowska" class="text-xs uppercase tracking-widest hover:text-white transition">Instagram</a>
                <a href="#" class="text-xs uppercase tracking-widest hover:text-white transition text-gray-600">Behance</a>
                <a href="https://linkedin.com" class="text-xs uppercase tracking-widest hover:text-white transition">LinkedIn</a>
            </div>
        </div>
    </footer>

</body>
</html>
