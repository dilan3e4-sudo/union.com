[index.html.html](https://github.com/user-attachments/files/29819769/index.html.html)
# unionmarketplace<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>unión.com | El marketplace de las mejores marcas</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>

    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#0056ff',
                            hover: '#0046d1',
                            light: '#e5edff'
                        },
                        alert: '#EF4444',
                        surface: '#F8F9FA',
                        dark: '#1A1A1A'
                    },
                    animation: {
                        'marquee': 'marquee 25s linear infinite',
                    },
                    keyframes: {
                        marquee: {
                            '0%': { transform: 'translateX(100%)' },
                            '100%': { transform: 'translateX(-100%)' }
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body { background-color: #F8F9FA; }
        
        /* Hide scrollbar for category menu */
        .scrollbar-hide::-webkit-scrollbar { display: none; }
        .scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Animations */
        @keyframes toast-slide-up {
            0% { transform: translateY(100%); opacity: 0; }
            10% { transform: translateY(0); opacity: 1; }
            90% { transform: translateY(0); opacity: 1; }
            100% { transform: translateY(100%); opacity: 0; }
        }
        .animate-toast {
            animation: toast-slide-up 3s ease-in-out forwards;
        }

        @keyframes badge-pop {
            0% { transform: scale(1); }
            50% { transform: scale(1.4); }
            100% { transform: scale(1); }
        }
        .animate-pop {
            animation: badge-pop 0.3s ease-out;
        }

        @keyframes fade-in {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in {
            animation: fade-in 0.5s ease-out forwards;
        }
    </style>
</head>
<body class="text-gray-900 antialiased overflow-x-hidden">

    <div class="bg-dark text-white text-xs font-medium py-2 px-4 relative overflow-hidden">
        <div class="max-w-7xl mx-auto flex justify-between items-center relative z-10">
            <div class="flex items-center gap-4 w-1/2 overflow-hidden whitespace-nowrap">
                <div class="animate-marquee sm:animate-none inline-block">
                    <span class="inline-flex items-center gap-1 mr-6"><i data-lucide="truck" class="w-3 h-3"></i> Despacho gratis desde $29.990</span>
                    <span class="inline-flex items-center gap-1"><i data-lucide="shield-check" class="w-3 h-3 text-green-400"></i> Compra 100% Segura</span>
                </div>
            </div>
            <div class="flex items-center gap-4 bg-dark pl-4 z-20">
                <div class="hidden md:flex items-center gap-3 mr-4 border-r border-gray-600 pr-4">
                    <a href="#" class="hover:text-brand transition-colors" title="Síguenos en Instagram"><i data-lucide="instagram" class="w-3.5 h-3.5"></i></a>
                    <a href="#" class="hover:text-brand transition-colors" title="Síguenos en Facebook"><i data-lucide="facebook" class="w-3.5 h-3.5"></i></a>
                    <a href="#" class="hover:text-brand transition-colors" title="Síguenos en Twitter"><i data-lucide="twitter" class="w-3.5 h-3.5"></i></a>
                    <a href="https://wa.me/5734001234567" target="_blank" class="hover:text-green-400 transition-colors flex items-center gap-1 ml-2 font-semibold">
                        <i data-lucide="phone" class="w-3.5 h-3.5 text-green-400"></i> +57 300 123 4567
                    </a>
                </div>
                <a href="#" class="hover:text-gray-300 transition-colors hidden sm:block">Centro de Ayuda</a>
                <a href="#" class="hover:text-gray-300 transition-colors">Sigue tu pedido</a>
            </div>
        </div>
    </div>

    <header class="bg-white sticky top-0 z-40 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 py-4">
            <div class="flex items-center justify-between gap-4 lg:gap-8">
                
                <!-- Mobile Menu Button & Logo -->
                <div class="flex items-center gap-3">
                    <button id="mobile-menu-btn" class="lg:hidden p-2 -ml-2 text-gray-700 hover:bg-gray-100 rounded-full transition-colors">
                        <i data-lucide="menu" class="w-6 h-6"></i>
                    </button>
                    <a href="#" class="text-2xl font-extrabold tracking-tight text-gray-900 flex items-center gap-1 hover:opacity-80 transition-opacity">
                        <div class="w-8 h-8 bg-brand rounded-lg flex items-center justify-center text-white">
                            <span class="font-black text-xl">u</span>
                        </div>
                        unión<span class="text-brand">.com</span>
                    </a>
                </div>

                <!-- Search Bar -->
                <div class="flex-1 max-w-2xl hidden md:block">
                    <div class="relative flex items-center w-full h-12 rounded-full bg-surface border border-gray-200 focus-within:border-brand focus-within:ring-2 focus-within:ring-brand/20 transition-all overflow-hidden shadow-inner">
                        <input type="text" placeholder="¿Qué estás buscando hoy?" class="w-full h-full bg-transparent pl-6 pr-14 text-sm outline-none placeholder-gray-500">
                        <button class="absolute right-1 w-10 h-10 bg-brand text-white rounded-full flex items-center justify-center hover:bg-brand-hover transition-transform hover:scale-105">
                            <i data-lucide="search" class="w-5 h-5"></i>
                        </button>
                    </div>
                </div>

                <!-- User & Cart Actions -->
                <div class="flex items-center gap-2 lg:gap-5">
                    <div class="hidden lg:block relative z-50">
                        <div id="user-menu-btn" class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-surface transition-colors border border-transparent hover:border-gray-100">
                            <div class="w-10 h-10 rounded-full bg-brand-light flex items-center justify-center text-brand">
                                <i data-lucide="user" class="w-5 h-5"></i>
                            </div>
                            <div class="flex flex-col text-sm">
                                <span class="font-semibold text-gray-800">Hola, Inicia sesión</span>
                                <span class="text-xs text-brand font-medium flex items-center gap-1">
                                    Mi Cuenta <i data-lucide="chevron-down" class="w-3 h-3"></i>
                                </span>
                            </div>
                        </div>

                        <!-- Dropdown Menu -->
                        <div id="user-dropdown" class="absolute top-full right-0 mt-2 w-64 bg-white rounded-2xl shadow-xl border border-gray-100 opacity-0 invisible transform scale-95 transition-all duration-200 origin-top-right">
                            <div class="p-4 border-b border-gray-100">
                                <h4 class="font-bold text-gray-900 mb-1">Bienvenido a unión.com</h4>
                                <p class="text-xs text-gray-500 mb-3">Ingresa para ver tus compras, favoritos y más.</p>
                                <button class="w-full bg-brand hover:bg-brand-hover text-white py-2 rounded-xl font-bold transition-colors text-sm shadow-md shadow-brand/20" onclick="showToast('Redirigiendo al inicio de sesión...')">Iniciar Sesión</button>
                                <div class="text-center mt-3">
                                    <span class="text-xs text-gray-500">¿Eres nuevo? <a href="#" class="text-brand font-bold hover:underline">Regístrate</a></span>
                                </div>
                            </div>
                            <div class="p-2">
                                <a href="#" class="flex items-center gap-3 px-3 py-2 text-sm text-gray-700 hover:bg-surface rounded-lg transition-colors"><i data-lucide="shopping-bag" class="w-4 h-4 text-gray-400"></i> Mis Compras</a>
                                <a href="#" class="flex items-center gap-3 px-3 py-2 text-sm text-gray-700 hover:bg-surface rounded-lg transition-colors"><i data-lucide="heart" class="w-4 h-4 text-gray-400"></i> Mis Favoritos</a>
                                <a href="#" class="flex items-center gap-3 px-3 py-2 text-sm text-gray-700 hover:bg-surface rounded-lg transition-colors"><i data-lucide="user-cog" class="w-4 h-4 text-gray-400"></i> Mi Perfil</a>
                                <a href="#" class="flex items-center gap-3 px-3 py-2 text-sm text-gray-700 hover:bg-surface rounded-lg transition-colors text-alert hover:bg-red-50"><i data-lucide="log-out" class="w-4 h-4"></i> Cerrar Sesión</a>
                            </div>
                        </div>
                    </div>

                    <!-- Cart Button -->
                    <button id="cart-btn" class="relative p-3 text-gray-700 hover:bg-surface rounded-full transition-colors">
                        <i data-lucide="shopping-cart" class="w-6 h-6"></i>
                        <span id="cart-badge" class="absolute top-1 right-1 bg-alert text-white text-[10px] font-bold w-5 h-5 flex items-center justify-center rounded-full border-2 border-white transform transition-transform scale-0 shadow-sm">0</span>
                    </button>
                </div>
            </div>
            
            <!-- Mobile Search -->
            <div class="mt-3 md:hidden">
                <div class="relative flex items-center w-full h-11 rounded-full bg-surface border border-gray-200 focus-within:border-brand transition-all overflow-hidden shadow-inner">
                    <input type="text" placeholder="¿Qué buscas?" class="w-full h-full bg-transparent pl-4 pr-12 text-sm outline-none">
                    <button class="absolute right-1 w-9 h-9 bg-brand text-white rounded-full flex items-center justify-center">
                        <i data-lucide="search" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </div>

        <div class="border-t border-gray-100 hidden md:block">
            <div class="max-w-7xl mx-auto px-4">
                <div class="flex items-center gap-8 overflow-x-auto scrollbar-hide py-3 text-sm font-medium text-gray-600">
                    <button class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="menu" class="w-4 h-4"></i> Todas las Categorías</button>
                    <a href="#" class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="smartphone" class="w-4 h-4"></i> Tecnología</a>
                    <a href="#" class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="shirt" class="w-4 h-4"></i> Moda y Calzado</a>
                    <a href="#" class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="sofa" class="w-4 h-4"></i> Hogar y Muebles</a>
                    <a href="#" class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="dumbbell" class="w-4 h-4"></i> Deportes</a>
                    <a href="#" class="flex items-center gap-2 hover:text-brand transition-colors whitespace-nowrap"><i data-lucide="tv" class="w-4 h-4"></i> Electrohogar</a>
                    <div class="h-4 w-px bg-gray-200 mx-2"></div>
                    <a href="#" class="flex items-center gap-2 text-alert hover:text-red-600 transition-colors whitespace-nowrap font-bold bg-red-50 px-3 py-1 rounded-full"><i data-lucide="tag" class="w-4 h-4"></i> Ofertas Especiales</a>
                </div>
            </div>
        </div>
    </header>

    <main class="pb-20">
        <section class="max-w-7xl mx-auto px-4 py-6">
            <div class="relative w-full h-[320px] md:h-[450px] rounded-3xl overflow-hidden shadow-xl group">
                <!-- Slides Container -->
                <div id="slider-container" class="w-full h-full relative">
                    <!-- Slide 1 -->
                    <div class="slide absolute inset-0 transition-opacity duration-1000 opacity-100 z-10">
                        <img src="https://m.media-amazon.com/images/I/81og24BEkEL.jpg" alt="Tecnología" class="absolute inset-0 w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-r from-black/90 via-black/50 to-transparent"></div>
                        <div class="absolute inset-0 flex flex-col justify-center px-8 md:px-16 max-w-2xl text-white">
                            <span class="inline-block bg-brand text-white font-bold tracking-wider uppercase text-xs mb-4 px-3 py-1 rounded-full w-fit">Semana Tech</span>
                            <h2 class="text-4xl md:text-6xl font-extrabold mb-4 leading-tight drop-shadow-lg">La revolución digital <br>en tus manos.</h2>
                            <p class="text-lg text-gray-200 mb-8 max-w-md drop-shadow">Hasta 40% de descuento en smartphones y laptops seleccionados.</p>
                            <button class="bg-brand hover:bg-brand-hover text-white px-8 py-3.5 rounded-full font-bold w-fit transition-transform hover:-translate-y-1 flex items-center gap-2 shadow-lg shadow-brand/40">
                                Ver Ofertas <i data-lucide="arrow-right" class="w-5 h-5"></i>
                            </button>
                        </div>
                    </div>
                    <!-- Slide 2 -->
                    <div class="slide absolute inset-0 transition-opacity duration-1000 opacity-0 z-0">
                        <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?q=80&w=2000&auto=format&fit=crop" alt="Moda" class="absolute inset-0 w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-r from-black/90 via-black/50 to-transparent"></div>
                        <div class="absolute inset-0 flex flex-col justify-center px-8 md:px-16 max-w-2xl text-white">
                            <span class="inline-block bg-pink-500 text-white font-bold tracking-wider uppercase text-xs mb-4 px-3 py-1 rounded-full w-fit">Nueva Colección</span>
                            <h2 class="text-4xl md:text-6xl font-extrabold mb-4 leading-tight drop-shadow-lg">Viste tu propio <br>estilo.</h2>
                            <p class="text-lg text-gray-200 mb-8 max-w-md drop-shadow">Descubre las últimas tendencias de temporada con envío express.</p>
                            <button class="bg-white text-gray-900 hover:bg-gray-100 px-8 py-3.5 rounded-full font-bold w-fit transition-transform hover:-translate-y-1 flex items-center gap-2 shadow-xl">
                                Comprar Ahora <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Slider Controls -->
                <button id="prev-slide" class="absolute left-4 top-1/2 -translate-y-1/2 w-12 h-12 bg-white/20 hover:bg-white/40 backdrop-blur-md text-white rounded-full flex items-center justify-center z-20 opacity-0 group-hover:opacity-100 transition-all duration-300 border border-white/30">
                    <i data-lucide="chevron-left" class="w-6 h-6"></i>
                </button>
                <button id="next-slide" class="absolute right-4 top-1/2 -translate-y-1/2 w-12 h-12 bg-white/20 hover:bg-white/40 backdrop-blur-md text-white rounded-full flex items-center justify-center z-20 opacity-0 group-hover:opacity-100 transition-all duration-300 border border-white/30">
                    <i data-lucide="chevron-right" class="w-6 h-6"></i>
                </button>

                <!-- Dots -->
                <div class="absolute bottom-6 left-1/2 -translate-x-1/2 flex gap-2 z-20" id="slider-dots">
                    <button class="w-8 h-2.5 rounded-full bg-brand transition-all duration-300 shadow-sm" data-index="0"></button>
                    <button class="w-2.5 h-2.5 rounded-full bg-white/50 hover:bg-white transition-all duration-300 shadow-sm" data-index="1"></button>
                </div>
            </div>
        </section>

        <section class="max-w-7xl mx-auto px-4 py-6">
            <div class="flex items-center justify-between mb-6">
                <h3 class="text-xl font-bold text-gray-900">Categorías Destacadas</h3>
            </div>
            <div class="flex gap-4 md:gap-8 overflow-x-auto scrollbar-hide pb-4">
                <!-- Categories -->
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-blue-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-blue-100">
                        <i data-lucide="smartphone" class="w-8 h-8 text-brand"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Celulares</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-orange-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-orange-100">
                        <i data-lucide="shirt" class="w-8 h-8 text-orange-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Moda</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-purple-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-purple-100">
                        <i data-lucide="monitor" class="w-8 h-8 text-purple-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Computación</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-green-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-green-100">
                        <i data-lucide="armchair" class="w-8 h-8 text-green-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Muebles</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-red-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-red-100">
                        <i data-lucide="gamepad-2" class="w-8 h-8 text-red-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Gamer</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-teal-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-teal-100">
                        <i data-lucide="dumbbell" class="w-8 h-8 text-teal-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Deportes</span>
                </a>
                <a href="#" class="flex flex-col items-center gap-3 min-w-[80px] group">
                    <div class="w-20 h-20 rounded-full bg-pink-50 flex items-center justify-center group-hover:scale-110 transition-transform duration-300 shadow-sm border border-pink-100">
                        <i data-lucide="sparkles" class="w-8 h-8 text-pink-500"></i>
                    </div>
                    <span class="text-sm font-medium text-gray-700 group-hover:text-brand">Belleza</span>
                </a>
            </div>
        </section>

        <section class="max-w-7xl mx-auto px-4 py-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Card 1 -->
                <a href="#" class="relative h-48 md:h-64 rounded-3xl overflow-hidden group shadow-md hover:shadow-xl transition-shadow">
                    <img src="https://images.unsplash.com/photo-1498049794561-7780e7231661?w=800" alt="Tecnología" class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent"></div>
                    <div class="absolute bottom-0 left-0 p-6 text-white w-full">
                        <h3 class="text-2xl font-bold mb-1">Mundo Gamer</h3>
                        <p class="text-sm text-gray-300 group-hover:text-white transition-colors flex items-center gap-1">Ver catálogo <i data-lucide="arrow-right" class="w-4 h-4 transform group-hover:translate-x-1 transition-transform"></i></p>
                    </div>
                </a>
                <!-- Card 2 -->
                <a href="#" class="relative h-48 md:h-64 rounded-3xl overflow-hidden group shadow-md hover:shadow-xl transition-shadow">
                    <img src="https://images.unsplash.com/photo-1445205170230-053b83016050?w=800" alt="Moda" class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent"></div>
                    <div class="absolute bottom-0 left-0 p-6 text-white w-full">
                        <h3 class="text-2xl font-bold mb-1">Sneakers</h3>
                        <p class="text-sm text-gray-300 group-hover:text-white transition-colors flex items-center gap-1">Ver catálogo <i data-lucide="arrow-right" class="w-4 h-4 transform group-hover:translate-x-1 transition-transform"></i></p>
                    </div>
                </a>
                <!-- Card 3 -->
                <a href="#" class="relative h-48 md:h-64 rounded-3xl overflow-hidden group shadow-md hover:shadow-xl transition-shadow">
                    <img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=800" alt="Hogar" class="absolute inset-0 w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent"></div>
                    <div class="absolute bottom-0 left-0 p-6 text-white w-full">
                        <h3 class="text-2xl font-bold mb-1">Deco Hogar</h3>
                        <p class="text-sm text-gray-300 group-hover:text-white transition-colors flex items-center gap-1">Ver catálogo <i data-lucide="arrow-right" class="w-4 h-4 transform group-hover:translate-x-1 transition-transform"></i></p>
                    </div>
                </a>
            </div>
        </section>

        <section class="max-w-7xl mx-auto px-4 py-12">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 gap-4">
                <div>
                    <h2 class="text-3xl font-extrabold text-gray-900 mb-2 flex items-center gap-3">
                        Ofertas del Día <i data-lucide="flame" class="text-alert w-8 h-8 fill-alert/20 animate-pulse"></i>
                    </h2>
                    <p class="text-gray-500">Los mejores productos a precios increíbles. ¡Por tiempo limitado!</p>
                </div>
                
                <!-- Category Filters -->
                <div class="flex gap-2 overflow-x-auto scrollbar-hide pb-2">
                    <button class="filter-btn active px-5 py-2.5 rounded-full text-sm font-semibold bg-gray-900 text-white transition-colors shadow-sm" data-filter="all">Todos</button>
                    <button class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-gray-600 border border-gray-200 hover:border-gray-900 hover:text-gray-900 transition-colors shadow-sm" data-filter="Tecnología">Tecnología</button>
                    <button class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-gray-600 border border-gray-200 hover:border-gray-900 hover:text-gray-900 transition-colors shadow-sm" data-filter="Moda">Moda</button>
                    <button class="filter-btn px-5 py-2.5 rounded-full text-sm font-semibold bg-white text-gray-600 border border-gray-200 hover:border-gray-900 hover:text-gray-900 transition-colors shadow-sm" data-filter="Hogar">Hogar</button>
                </div>
            </div>

            <!-- Product Grid -->
            <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Products will be injected here via JS -->
            </div>
            
            <div class="mt-10 text-center">
                <button class="bg-white border-2 border-brand text-brand hover:bg-brand hover:text-white px-8 py-3 rounded-full font-bold transition-colors inline-flex items-center gap-2">
                    Cargar más productos <i data-lucide="refresh-cw" class="w-4 h-4"></i>
                </button>
            </div>
        </section>

        <section class="border-t border-gray-200 bg-white mt-12 py-16">
            <div class="max-w-7xl mx-auto px-4">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 divide-y md:divide-y-0 md:divide-x divide-gray-100">
                    <div class="flex flex-col items-center text-center px-4 pt-6 md:pt-0">
                        <div class="w-16 h-16 bg-brand-light text-brand rounded-2xl flex items-center justify-center mb-4 transform hover:rotate-12 transition-transform">
                            <i data-lucide="truck" class="w-8 h-8"></i>
                        </div>
                        <h4 class="text-lg font-bold text-gray-900 mb-2">Despacho en 24 hrs</h4>
                        <p class="text-sm text-gray-500">Recibe tus compras al día siguiente en productos seleccionados.</p>
                    </div>
                    <div class="flex flex-col items-center text-center px-4 pt-6 md:pt-0">
                        <div class="w-16 h-16 bg-brand-light text-brand rounded-2xl flex items-center justify-center mb-4 transform hover:rotate-12 transition-transform">
                            <i data-lucide="store" class="w-8 h-8"></i>
                        </div>
                        <h4 class="text-lg font-bold text-gray-900 mb-2">Retiro en Tienda Gratis</h4>
                        <p class="text-sm text-gray-500">Compra online y retira el mismo día en más de 50 sucursales.</p>
                    </div>
                    <div class="flex flex-col items-center text-center px-4 pt-6 md:pt-0">
                        <div class="w-16 h-16 bg-brand-light text-brand rounded-2xl flex items-center justify-center mb-4 transform hover:rotate-12 transition-transform">
                            <i data-lucide="refresh-cw" class="w-8 h-8"></i>
                        </div>
                        <h4 class="text-lg font-bold text-gray-900 mb-2">Garantía de Satisfacción</h4>
                        <p class="text-sm text-gray-500">Tienes 30 días para realizar cambios o devoluciones sin costo.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Newsletter Section -->
        <section class="bg-brand py-16">
            <div class="max-w-4xl mx-auto px-4 text-center">
                <h3 class="text-3xl font-extrabold text-white mb-4">¡No te pierdas ninguna oferta!</h3>
                <p class="text-brand-light mb-8 text-lg">Suscríbete a nuestro newsletter y recibe un cupón de $10.000 de descuento en tu primera compra.</p>
                <form class="flex flex-col sm:flex-row gap-3 justify-center" onsubmit="event.preventDefault(); showToast('¡Gracias por suscribirte!'); this.reset();">
                    <input type="email" placeholder="Tu correo electrónico" required class="px-6 py-4 rounded-full w-full sm:w-96 text-gray-900 outline-none focus:ring-4 ring-brand-light/50">
                    <button type="submit" class="bg-gray-900 hover:bg-black text-white px-8 py-4 rounded-full font-bold transition-colors whitespace-nowrap shadow-lg">
                        Suscribirme
                    </button>
                </form>
            </div>
        </section>
    </main>

    <footer class="bg-dark text-white pt-16 pb-8">
        <div class="max-w-7xl mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
                <div>
                    <a href="#" class="text-3xl font-extrabold tracking-tight text-white mb-6 flex items-center gap-2">
                        <div class="w-8 h-8 bg-brand rounded flex items-center justify-center text-white">
                            <span class="font-black text-xl">u</span>
                        </div>
                        unión<span class="text-brand">.com</span>
                    </a>
                    <p class="text-gray-400 text-sm mb-6 leading-relaxed">El marketplace de retail más grande, con todo lo que necesitas a un clic de distancia. Calidad y confianza garantizada.</p>
                    <div class="flex items-center gap-4">
                        <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-brand hover:-translate-y-1 transition-all"><i data-lucide="instagram" class="w-5 h-5"></i></a>
                        <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-brand hover:-translate-y-1 transition-all"><i data-lucide="facebook" class="w-5 h-5"></i></a>
                        <a href="#" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center hover:bg-brand hover:-translate-y-1 transition-all"><i data-lucide="twitter" class="w-5 h-5"></i></a>
                    </div>
                </div>
                
                <div>
                    <h5 class="text-lg font-bold mb-4 text-gray-200">Servicio al Cliente</h5>
                    <ul class="space-y-3 text-gray-400 text-sm">
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Centro de Ayuda</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Seguimiento de despacho</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Cambios y Devoluciones</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Términos y Condiciones</a></li>
                    </ul>
                </div>

                <div>
                    <h5 class="text-lg font-bold mb-4 text-gray-200">Categorías Populares</h5>
                    <ul class="space-y-3 text-gray-400 text-sm">
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Smartphones</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Zapatillas Mujer</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Televisores</a></li>
                        <li><a href="#" class="hover:text-white transition-colors flex items-center gap-2"><i data-lucide="chevron-right" class="w-3 h-3"></i> Línea Blanca</a></li>
                    </ul>
                </div>

                <div>
                    <h5 class="text-lg font-bold mb-4 text-gray-200">Medios de Pago</h5>
                    <p class="text-gray-400 text-sm mb-4">Compra de forma segura usando tus tarjetas o tu cuenta CMR.</p>
                    <div class="flex gap-2">
                        <div class="w-12 h-8 bg-white rounded flex items-center justify-center text-xs font-bold text-gray-900">CMR</div>
                        <div class="w-12 h-8 bg-white rounded flex items-center justify-center text-xs font-bold text-blue-900">VISA</div>
                        <div class="w-12 h-8 bg-white rounded flex items-center justify-center text-xs font-bold text-red-600">MC</div>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-800 pt-8 flex flex-col md:flex-row items-center justify-between text-gray-500 text-xs">
                <p>&copy; 2026 unión.com Marketplace. Todos los derechos reservados.</p>
                <p class="mt-2 md:mt-0">Precios válidos solo para compras en internet.</p>
            </div>
        </div>
    </footer>

    <!-- Cart Overlay -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 hidden opacity-0 transition-opacity duration-300"></div>
    
    <!-- Cart Panel -->
    <div id="cart-drawer" class="fixed top-0 right-0 h-full w-full sm:w-[420px] bg-white z-50 transform translate-x-full transition-transform duration-300 ease-in-out shadow-2xl flex flex-col">
        <!-- Header -->
        <div class="px-6 py-5 border-b border-gray-100 flex items-center justify-between bg-surface">
            <h3 class="text-lg font-bold text-gray-900 flex items-center gap-2">
                <i data-lucide="shopping-cart" class="w-5 h-5 text-brand"></i> Tu Bolsa de Compras
            </h3>
            <button id="close-cart" class="p-2 text-gray-400 hover:text-gray-900 hover:bg-gray-200 rounded-full transition-colors">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- Shipping Progress -->
        <div class="px-6 py-4 bg-brand-light/30 border-b border-gray-100">
            <div class="flex justify-between text-xs mb-2 text-gray-700" id="shipping-msg-text">
                Agrega productos para envío gratis
            </div>
            <div class="w-full bg-gray-200 rounded-full h-2 overflow-hidden shadow-inner">
                <div class="bg-brand h-2 rounded-full transition-all duration-500 w-0" id="shipping-progress"></div>
            </div>
        </div>

        <!-- Cart Items Container -->
        <div id="cart-items" class="flex-1 overflow-y-auto p-6 flex flex-col gap-6 bg-white">
            <!-- Empty state (default) -->
            <div id="empty-cart-msg" class="flex flex-col items-center justify-center h-full text-center space-y-4">
                <div class="w-24 h-24 bg-surface rounded-full flex items-center justify-center text-gray-300 shadow-inner">
                    <i data-lucide="shopping-bag" class="w-10 h-10"></i>
                </div>
                <div>
                    <p class="font-bold text-gray-900 mb-1 text-lg">Tu bolsa está vacía</p>
                    <p class="text-sm text-gray-500 max-w-[250px] mx-auto">¡Agrega productos y descubre nuestras increíbles ofertas de hoy!</p>
                </div>
                <button id="start-shopping-btn" class="mt-4 bg-gray-900 hover:bg-black text-white px-6 py-2.5 rounded-full font-semibold transition-colors">Comenzar a comprar</button>
            </div>
            <!-- Dynamic items will go here -->
        </div>

        <!-- Footer / Subtotal -->
        <div class="border-t border-gray-100 p-6 bg-surface">
            <div class="flex justify-between items-center mb-2 text-gray-600 text-sm">
                <span>Descuentos</span>
                <span class="text-green-600 font-medium">Calculados en productos</span>
            </div>
            <div class="flex justify-between items-center mb-6 text-gray-900">
                <span class="font-bold text-lg">Subtotal</span>
                <span id="cart-subtotal" class="font-extrabold text-2xl">$ 0</span>
            </div>
            <button id="checkout-btn" class="w-full bg-brand hover:bg-brand-hover text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2 transition-colors disabled:opacity-50 disabled:cursor-not-allowed shadow-lg shadow-brand/30" disabled>
                Proceder al Pago <i data-lucide="lock" class="w-4 h-4"></i>
            </button>
        </div>
    </div>

    <a href="https://wa.me/5734001234567" target="_blank" class="fixed bottom-6 left-6 z-50 bg-[#25D366] text-white p-4 rounded-full shadow-lg hover:shadow-2xl hover:scale-110 transition-all duration-300 group flex items-center gap-0 overflow-hidden cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24" class="w-6 h-6 fill-current" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51h-.57c-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        <span class="max-w-0 overflow-hidden whitespace-nowrap group-hover:max-w-xs group-hover:ml-3 transition-all duration-500 font-bold text-sm">Ventas / Ayuda</span>
    </a>

    <!-- Modals and Toasts -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-3"></div>

    <div id="checkout-modal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-[60] hidden flex items-center justify-center px-4 opacity-0 transition-opacity duration-300">
        <div class="bg-white rounded-3xl p-8 max-w-sm w-full text-center shadow-2xl transform scale-95 transition-transform duration-300">
            <div class="w-20 h-20 bg-green-100 text-green-500 rounded-full flex items-center justify-center mx-auto mb-6">
                <i data-lucide="check-circle-2" class="w-10 h-10"></i>
            </div>
            <h3 class="text-2xl font-bold text-gray-900 mb-2">¡Compra Exitosa!</h3>
            <p class="text-gray-500 mb-6">Tu pago ha sido procesado de forma segura. Enviaremos los detalles a tu correo electrónico.</p>
            <button id="close-modal-btn" class="w-full bg-gray-900 hover:bg-gray-800 text-white py-3 rounded-xl font-semibold transition-colors">
                Volver al inicio
            </button>
        </div>
    </div>

    <div id="mobile-menu" class="fixed inset-0 bg-white z-[60] transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="p-4 border-b border-gray-100 flex items-center justify-between">
            <a href="#" class="text-2xl font-extrabold tracking-tight text-gray-900 flex items-center gap-1">
                <div class="w-6 h-6 bg-brand rounded flex items-center justify-center text-white">
                    <span class="font-black text-sm">u</span>
                </div>
                unión<span class="text-brand">.com</span>
            </a>
            <button id="close-mobile-menu" class="p-2 text-gray-400 hover:text-gray-900 hover:bg-gray-100 rounded-full transition-colors">
                <i data-lucide="x" class="w-6 h-6"></i>
            </button>
        </div>
        <div class="p-4 flex-1 overflow-y-auto">
            <div class="flex items-center gap-3 p-4 bg-surface rounded-xl mb-6 border border-gray-100">
                <div class="w-12 h-12 rounded-full bg-brand flex items-center justify-center text-white">
                    <i data-lucide="user" class="w-6 h-6"></i>
                </div>
                <div>
                    <p class="font-bold text-gray-900">Inicia sesión</p>
                    <p class="text-xs text-brand font-medium">unión CMR 0% interés</p>
                </div>
            </div>
            <h4 class="font-bold text-gray-400 uppercase text-xs tracking-wider mb-4 px-2">Navegación</h4>
            <ul class="space-y-1">
                <li><a href="#" class="flex items-center gap-3 px-4 py-3 hover:bg-gray-50 rounded-xl font-medium text-gray-700 transition-colors"><i data-lucide="smartphone" class="w-5 h-5 text-gray-400"></i> Tecnología</a></li>
                <li><a href="#" class="flex items-center gap-3 px-4 py-3 hover:bg-gray-50 rounded-xl font-medium text-gray-700 transition-colors"><i data-lucide="shirt" class="w-5 h-5 text-gray-400"></i> Moda y Calzado</a></li>
                <li><a href="#" class="flex items-center gap-3 px-4 py-3 hover:bg-gray-50 rounded-xl font-medium text-gray-700 transition-colors"><i data-lucide="sofa" class="w-5 h-5 text-gray-400"></i> Hogar y Muebles</a></li>
                <li><a href="#" class="flex items-center gap-3 px-4 py-3 hover:bg-gray-50 rounded-xl font-medium text-gray-700 transition-colors"><i data-lucide="dumbbell" class="w-5 h-5 text-gray-400"></i> Deportes</a></li>
                <li><a href="#" class="flex items-center gap-3 px-4 py-3 hover:bg-red-50 rounded-xl font-medium text-alert transition-colors"><i data-lucide="tag" class="w-5 h-5 text-alert"></i> Ofertas Especiales</a></li>
            </ul>
        </div>
        <div class="p-6 border-t border-gray-100 bg-surface">
            <a href="#" class="text-sm font-medium text-gray-600 flex items-center justify-center gap-2 hover:text-brand transition-colors">
                <i data-lucide="headphones" class="w-4 h-4"></i> Centro de Ayuda
            </a>
        </div>
    </div>

    <script>
        // Formateador de moneda (CLP / General Latino)
        const formatMoney = (amount) => {
            return '$ ' + amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ".");
        };

        // Constantes
        const FREE_SHIPPING_THRESHOLD = 29990;

        // Base de Datos de Productos Expandida
        const productsDB = [
            {
                id: 1,
                brand: "SAMSUNG",
                name: "Galaxy S24 Ultra 512GB",
                description: "Smartphone Titanium con IA integrada y cámara 200MP.",
                category: "Tecnología",
                normalPrice: 1499990,
                salePrice: 1199990,
                discount: 20,
                badge: "Nuevo",
                image: "https://images.unsplash.com/photo-1610945265064-0e34e5519bbf?w=500"
            },
            {
                id: 2,
                brand: "VANS",
                name: "Zapatillas Old Skool Clásicas",
                description: "El clásico modelo de skate en lona y gamuza negra.",
                category: "Moda",
                normalPrice: 64990,
                salePrice: 45490,
                discount: 30,
                image: "https://images.unsplash.com/photo-1525966222134-fcfa99b8ae77?w=500"
            },
            {
                id: 3,
                brand: "APPLE",
                name: "MacBook Pro 14\" M3",
                description: "Chip M3, 8GB RAM, 512GB SSD. Color Space Gray.",
                category: "Tecnología",
                normalPrice: 1799990,
                salePrice: 1529990,
                discount: 15,
                image: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=500"
            },
            {
                id: 4,
                brand: "NINJA",
                name: "Air Fryer Max XL 5.2L",
                description: "Freidora de aire multifunción con tecnología crujiente.",
                category: "Hogar",
                normalPrice: 149990,
                salePrice: 89990,
                discount: 40,
                badge: "Más vendido",
                image: "https://www.pinglinkscellular.com/media/catalog/product/cache/736ec14ccddf020c29d48556886465fe/s/c/screenshot_2025-12-01_at_12.58.37_pm.png"
            },
            {
                id: 5,
                brand: "LG",
                name: "Smart TV 65\" OLED 4K C3",
                description: "Procesador α9 Gen6, píxeles autoiluminados, webOS.",
                category: "Tecnología",
                normalPrice: 1999990,
                salePrice: 999990,
                discount: 50,
                image: "https://images.unsplash.com/photo-1593359677879-a4bb92f829d1?w=500"
            },
            {
                id: 6,
                brand: "COLUMBIA",
                name: "Chaqueta Watertight II",
                description: "Chaqueta impermeable ligera, ideal para outdoor.",
                category: "Moda",
                normalPrice: 99990,
                salePrice: 59990,
                discount: 40,
                image: "https://images.unsplash.com/photo-1559551409-dadc959f76b8?w=500"
            },
            {
                id: 7,
                brand: "NIKE",
                name: "Air Force 1 '07",
                description: "El ícono del básquetbol rediseñado para el día a día.",
                category: "Moda",
                normalPrice: 109990,
                salePrice: 87990,
                discount: 20,
                badge: "Tendencia",
                image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
            },
            {
                id: 8,
                brand: "TENDENCIA",
                name: "Sillón Cuerina Vintage 3 Cuerpos",
                description: "Sofá estilo retro con patas de madera nativa.",
                category: "Hogar",
                normalPrice: 450990,
                salePrice: 299990,
                discount: 33,
                image: "https://images.unsplash.com/photo-1493663284031-b7e3aefcae8e?w=500"
            },
            {
                id: 9,
                brand: "SONY",
                name: "Audífonos WH-1000XM5",
                description: "Cancelación de ruido líder en la industria, batería de 30h.",
                category: "Tecnología",
                normalPrice: 349990,
                salePrice: 279990,
                discount: 20,
                image: "https://images.unsplash.com/photo-1618366712010-f4ae9c647dcb?w=500"
            },
            {
                id: 10,
                brand: "KITCHENAID",
                name: "Batidora Artisan 4.7L",
                description: "Batidora de pedestal icónica, cabezal inclinable.",
                category: "Hogar",
                normalPrice: 499990,
                salePrice: 399990,
                discount: 20,
                image: "https://acdn.mitiendanube.com/stores/093/002/products/5ksm60spxer-_5-95afe27e672b3765fc17290094586626-1024-1024.jpeg"
            },
            {
                id: 11,
                brand: "LEVI'S",
                name: "Jeans 501 Original Fit",
                description: "El clásico jean recto, cierre de botones.",
                category: "Moda",
                normalPrice: 59990,
                salePrice: 39990,
                discount: 33,
                image: "https://tse1.mm.bing.net/th/id/OIP.E_wGEnoYGB0EknsUFMpr2gHaJQ?cb=thfvnextfalcon4&pid=ImgDet&w=474&h=592&rs=1&o=7&rm=3"
            },
            {
                id: 12,
                brand: "NINTENDO",
                name: "Consola Switch OLED",
                description: "Pantalla OLED de 7\", soporte ajustable, audio mejorado.",
                category: "Tecnología",
                normalPrice: 369990,
                salePrice: 299990,
                discount: 18,
                badge: "Popular",
                image: "https://cdn.shopify.com/s/files/1/2371/3027/files/gallery_oled_slideItem1.jpg?v=1658477063"
            }
        ];

        // Estado Global
        let cart = [];
        let wishlist = new Set();
        
        // Elementos del DOM
        const productGrid = document.getElementById('product-grid');
        const cartBadge = document.getElementById('cart-badge');
        const cartDrawer = document.getElementById('cart-drawer');
        const cartOverlay = document.getElementById('cart-overlay');
        const cartItemsContainer = document.getElementById('cart-items');
        const cartSubtotalEl = document.getElementById('cart-subtotal');
        const emptyCartMsg = document.getElementById('empty-cart-msg');
        const checkoutBtn = document.getElementById('checkout-btn');
        const toastContainer = document.getElementById('toast-container');
        
        // Shipping DOM Elements
        const shippingProgressBar = document.getElementById('shipping-progress');
        const shippingMsgText = document.getElementById('shipping-msg-text');

        function renderProducts(filterCategory = 'all') {
            productGrid.innerHTML = '';
            
            const filteredProducts = filterCategory === 'all' 
                ? productsDB 
                : productsDB.filter(p => p.category === filterCategory);

            filteredProducts.forEach(product => {
                const isWished = wishlist.has(product.id);
                const heartClass = isWished ? 'text-red-500 bg-red-50' : 'text-gray-400 bg-white/80';
                const heartFill = isWished ? 'currentColor' : 'none';
                
                const card = document.createElement('div');
                card.className = 'bg-white rounded-2xl p-4 shadow-sm hover:shadow-xl transition-all duration-300 fade-in flex flex-col h-full relative group border border-gray-100 hover:border-brand/30';
                
                card.innerHTML = `
                    <!-- Like Button -->
                    <button onclick="toggleWishlist(${product.id}, this)" class="absolute top-6 left-6 z-10 p-2 backdrop-blur rounded-full hover:scale-110 transition-all shadow-sm ${heartClass}">
                        <i data-lucide="heart" class="w-4 h-4" fill="${heartFill}"></i>
                    </button>
                    
                    <!-- Image Container -->
                    <div class="aspect-square rounded-xl overflow-hidden mb-4 relative bg-gray-50 cursor-pointer">
                        <img src="${product.image}" alt="${product.name}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <!-- Badges -->
                        <div class="absolute top-2 right-2 flex flex-col gap-1 items-end">
                            <div class="bg-alert text-white text-xs font-black px-2 py-1 rounded-lg shadow-sm">
                                -${product.discount}%
                            </div>
                            ${product.badge ? `<div class="bg-gray-900 text-white text-[10px] font-bold px-2 py-1 rounded-lg uppercase tracking-wider">${product.badge}</div>` : ''}
                        </div>
                    </div>
                    
                    <!-- Content -->
                    <div class="flex-1 flex flex-col">
                        <span class="text-xs font-bold text-gray-400 tracking-wider mb-1 uppercase">${product.brand}</span>
                        <h3 class="text-sm font-bold text-gray-900 leading-tight mb-1 line-clamp-2 cursor-pointer hover:text-brand transition-colors">${product.name}</h3>
                        <p class="text-xs text-gray-500 line-clamp-2 mb-3">${product.description}</p>
                        
                        <div class="mt-auto">
                            <div class="flex items-end gap-2 mb-3">
                                <span class="text-xl font-extrabold text-gray-900">${formatMoney(product.salePrice)}</span>
                                <span class="text-xs text-gray-400 line-through mb-1">${formatMoney(product.normalPrice)}</span>
                            </div>
                            <button onclick="addToCart(${product.id})" class="w-full bg-white hover:bg-brand hover:text-white text-brand font-bold py-2.5 rounded-xl transition-all flex items-center justify-center gap-2 text-sm border-2 border-brand/20 hover:border-brand shadow-sm">
                                <i data-lucide="shopping-cart" class="w-4 h-4"></i> Agregar
                            </button>
                        </div>
                    </div>
                `;
                productGrid.appendChild(card);
            });
            lucide.createIcons();
        }

        window.toggleWishlist = (productId, btnElement) => {
            const icon = btnElement.querySelector('i');
            if(wishlist.has(productId)){
                wishlist.delete(productId);
                btnElement.classList.remove('text-red-500', 'bg-red-50');
                btnElement.classList.add('text-gray-400', 'bg-white/80');
                icon.setAttribute('fill', 'none');
                showToast('Eliminado de favoritos');
            } else {
                wishlist.add(productId);
                btnElement.classList.remove('text-gray-400', 'bg-white/80');
                btnElement.classList.add('text-red-500', 'bg-red-50');
                icon.setAttribute('fill', 'currentColor');
                // Animation trigger
                btnElement.classList.add('animate-pop');
                setTimeout(() => btnElement.classList.remove('animate-pop'), 300);
                showToast('Agregado a favoritos ❤️');
            }
        };

        window.addToCart = (productId) => {
            const product = productsDB.find(p => p.id === productId);
            if (!product) return;

            const existingItem = cart.find(item => item.id === productId);
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({ ...product, quantity: 1 });
            }

            updateCartUI();
            showToast(`Se agregó ${product.name} a tu bolsa.`);
            
            // Badge Animation
            cartBadge.classList.remove('scale-0');
            cartBadge.classList.remove('animate-pop');
            void cartBadge.offsetWidth; // Trigger reflow
            cartBadge.classList.add('animate-pop');
        };

        window.updateQuantity = (productId, delta) => {
            const item = cart.find(i => i.id === productId);
            if (item) {
                item.quantity += delta;
                if (item.quantity <= 0) {
                    removeFromCart(productId);
                } else {
                    updateCartUI();
                }
            }
        };

        window.removeFromCart = (productId) => {
            cart = cart.filter(item => item.id !== productId);
            updateCartUI();
        };

        function updateCartUI() {
            let subtotal = 0;
            const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
            
            // Update Badge
            cartBadge.textContent = totalItems;
            if (totalItems === 0) {
                cartBadge.classList.add('scale-0');
            } else {
                cartBadge.classList.remove('scale-0');
            }

            // Update Drawer Items
            if (cart.length === 0) {
                cartItemsContainer.innerHTML = '';
                cartItemsContainer.appendChild(emptyCartMsg);
                emptyCartMsg.style.display = 'flex';
                checkoutBtn.disabled = true;
                cartSubtotalEl.textContent = '$ 0';
            } else {
                emptyCartMsg.style.display = 'none';
                cartItemsContainer.innerHTML = '';
                
                cart.forEach(item => {
                    subtotal += item.salePrice * item.quantity;
                    
                    const itemEl = document.createElement('div');
                    itemEl.className = 'flex gap-4 fade-in bg-surface/50 p-3 rounded-2xl border border-gray-100';
                    itemEl.innerHTML = `
                        <div class="w-20 h-20 bg-white rounded-xl overflow-hidden flex-shrink-0 border border-gray-100">
                            <img src="${item.image}" alt="${item.name}" class="w-full h-full object-cover">
                        </div>
                        <div class="flex-1 flex flex-col justify-between">
                            <div>
                                <h4 class="text-sm font-bold text-gray-900 leading-tight line-clamp-2">${item.name}</h4>
                                <span class="text-brand font-extrabold text-sm">${formatMoney(item.salePrice)}</span>
                            </div>
                            <div class="flex items-center justify-between mt-2">
                                <div class="flex items-center gap-3 bg-white border border-gray-200 rounded-lg px-2 py-1 shadow-sm">
                                    <button onclick="updateQuantity(${item.id}, -1)" class="text-gray-500 hover:text-brand transition-colors"><i data-lucide="minus" class="w-3 h-3"></i></button>
                                    <span class="text-sm font-semibold w-4 text-center">${item.quantity}</span>
                                    <button onclick="updateQuantity(${item.id}, 1)" class="text-gray-500 hover:text-brand transition-colors"><i data-lucide="plus" class="w-3 h-3"></i></button>
                                </div>
                                <button onclick="removeFromCart(${item.id})" class="text-gray-400 hover:text-alert text-xs underline font-medium transition-colors">Eliminar</button>
                            </div>
                        </div>
                    `;
                    cartItemsContainer.appendChild(itemEl);
                });

                cartSubtotalEl.textContent = formatMoney(subtotal);
                checkoutBtn.disabled = false;
            }

            // Update Free Shipping Progress
            if (subtotal >= FREE_SHIPPING_THRESHOLD) {
                shippingMsgText.innerHTML = '<span class="text-green-600 font-bold flex items-center gap-1"><i data-lucide="check-circle-2" class="w-4 h-4"></i> ¡Tienes envío gratis!</span>';
                shippingProgressBar.style.width = '100%';
                shippingProgressBar.className = 'h-2 rounded-full transition-all duration-500 bg-green-500';
            } else {
                const remaining = FREE_SHIPPING_THRESHOLD - subtotal;
                shippingMsgText.innerHTML = `Te faltan <span class="font-bold text-brand">${formatMoney(remaining)}</span> para envío gratis`;
                const percentage = Math.min((subtotal / FREE_SHIPPING_THRESHOLD) * 100, 100);
                shippingProgressBar.style.width = `${percentage}%`;
                shippingProgressBar.className = 'h-2 rounded-full transition-all duration-500 bg-brand';
            }

            lucide.createIcons();
        }

        // Drawer Toggle
        const toggleCart = (show) => {
            if (show) {
                cartOverlay.classList.remove('hidden');
                setTimeout(() => cartOverlay.classList.remove('opacity-0'), 10);
                cartDrawer.classList.remove('translate-x-full');
                document.body.style.overflow = 'hidden';
            } else {
                cartOverlay.classList.add('opacity-0');
                cartDrawer.classList.add('translate-x-full');
                setTimeout(() => cartOverlay.classList.add('hidden'), 300);
                document.body.style.overflow = '';
            }
        };

        document.getElementById('cart-btn').addEventListener('click', () => toggleCart(true));
        document.getElementById('close-cart').addEventListener('click', () => toggleCart(false));
        cartOverlay.addEventListener('click', () => toggleCart(false));
        document.getElementById('start-shopping-btn').addEventListener('click', () => toggleCart(false));

        // Mobile Menu Toggle
        const mobileMenu = document.getElementById('mobile-menu');
        const toggleMobileMenu = (show) => {
            if(show){
                mobileMenu.classList.remove('-translate-x-full');
                document.body.style.overflow = 'hidden';
            } else {
                mobileMenu.classList.add('-translate-x-full');
                document.body.style.overflow = '';
            }
        };
        document.getElementById('mobile-menu-btn').addEventListener('click', () => toggleMobileMenu(true));
        document.getElementById('close-mobile-menu').addEventListener('click', () => toggleMobileMenu(false));

        // Toast Notification
        window.showToast = function(message) {
            const toast = document.createElement('div');
            toast.className = 'bg-gray-900 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 animate-toast';
            toast.innerHTML = `
                <div class="bg-brand rounded-full p-1"><i data-lucide="check" class="w-3 h-3 text-white"></i></div>
                <span class="text-sm font-medium">${message}</span>
            `;
            toastContainer.appendChild(toast);
            lucide.createIcons();

            setTimeout(() => {
                toast.remove();
            }, 3000);
        }

        // Category Filters
        const filterBtns = document.querySelectorAll('.filter-btn');
        filterBtns.forEach(btn => {
            btn.addEventListener('click', (e) => {
                filterBtns.forEach(b => {
                    b.classList.remove('bg-gray-900', 'text-white', 'active');
                    b.classList.add('bg-white', 'text-gray-600');
                });
                e.target.classList.remove('bg-white', 'text-gray-600');
                e.target.classList.add('bg-gray-900', 'text-white', 'active');
                renderProducts(e.target.dataset.filter);
            });
        });

        const slides = document.querySelectorAll('.slide');
        const dots = document.querySelectorAll('#slider-dots button');
        let currentSlide = 0;
        let slideInterval;

        function goToSlide(index) {
            slides[currentSlide].classList.remove('opacity-100', 'z-10');
            slides[currentSlide].classList.add('opacity-0', 'z-0');
            
            dots[currentSlide].classList.remove('w-8', 'bg-brand');
            dots[currentSlide].classList.add('w-2.5', 'bg-white/50');

            currentSlide = index;

            slides[currentSlide].classList.remove('opacity-0', 'z-0');
            slides[currentSlide].classList.add('opacity-100', 'z-10');
            
            dots[currentSlide].classList.remove('w-2.5', 'bg-white/50');
            dots[currentSlide].classList.add('w-8', 'bg-brand');
        }

        function nextSlide() {
            let next = (currentSlide + 1) % slides.length;
            goToSlide(next);
        }

        function prevSlide() {
            let prev = (currentSlide - 1 + slides.length) % slides.length;
            goToSlide(prev);
        }

        document.getElementById('next-slide').addEventListener('click', () => {
            nextSlide();
            resetInterval();
        });
        document.getElementById('prev-slide').addEventListener('click', () => {
            prevSlide();
            resetInterval();
        });
        
        dots.forEach((dot, index) => {
            dot.addEventListener('click', () => {
                goToSlide(index);
                resetInterval();
            });
        });

        function resetInterval() {
            clearInterval(slideInterval);
            slideInterval = setInterval(nextSlide, 8000);
        }

        const checkoutModal = document.getElementById('checkout-modal');
        const closeModalBtn = document.getElementById('close-modal-btn');

        checkoutBtn.addEventListener('click', () => {
            checkoutBtn.innerHTML = '<i data-lucide="loader-2" class="w-5 h-5 animate-spin"></i> Procesando...';
            lucide.createIcons();
            
            setTimeout(() => {
                toggleCart(false);
                checkoutModal.classList.remove('hidden');
                setTimeout(() => {
                    checkoutModal.classList.remove('opacity-0');
                    checkoutModal.querySelector('div').classList.remove('scale-95');
                }, 10);
                
                cart = [];
                updateCartUI();
                
                checkoutBtn.innerHTML = 'Proceder al Pago <i data-lucide="lock" class="w-4 h-4"></i>';
                lucide.createIcons();
            }, 1500);
        });

        closeModalBtn.addEventListener('click', () => {
            checkoutModal.classList.add('opacity-0');
            checkoutModal.querySelector('div').classList.add('scale-95');
            setTimeout(() => checkoutModal.classList.add('hidden'), 300);
        });

        const userMenuBtn = document.getElementById('user-menu-btn');
        const userDropdown = document.getElementById('user-dropdown');
        let isUserMenuOpen = false;

        if (userMenuBtn && userDropdown) {
            userMenuBtn.addEventListener('click', (e) => {
                e.stopPropagation();
                isUserMenuOpen = !isUserMenuOpen;
                if (isUserMenuOpen) {
                    userDropdown.classList.remove('opacity-0', 'invisible', 'scale-95');
                    userDropdown.classList.add('opacity-100', 'visible', 'scale-100');
                } else {
                    userDropdown.classList.add('opacity-0', 'invisible', 'scale-95');
                    userDropdown.classList.remove('opacity-100', 'visible', 'scale-100');
                }
            });

            // Cerrar al hacer clic fuera del menú
            document.addEventListener('click', (e) => {
                if (isUserMenuOpen && !userDropdown.contains(e.target)) {
                    isUserMenuOpen = false;
                    userDropdown.classList.add('opacity-0', 'invisible', 'scale-95');
                    userDropdown.classList.remove('opacity-100', 'visible', 'scale-100');
                }
            });
            
            // Evitar que se cierre si se hace clic dentro del propio dropdown
            userDropdown.addEventListener('click', (e) => e.stopPropagation());
        }

        // Initialize App
        lucide.createIcons();
        renderProducts();
        updateCartUI();
        slideInterval = setInterval(nextSlide, 8000);

    </script>
</body>
</html>
