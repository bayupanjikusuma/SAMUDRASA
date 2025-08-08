<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Premium Product Showcase</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="container">
            <div class="nav-brand">
                <h1>PREMIUM</h1>
            </div>
            <nav class="nav">
                <a href="#home" class="nav-link">Home</a>
                <a href="#products" class="nav-link">Products</a>
                <a href="#about" class="nav-link">About</a>
                <a href="#contact" class="nav-link">Contact</a>
            </nav>
            <div class="nav-toggle">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1 class="hero-title">Experience Luxury with Beginner-Friendly Design</h1>
                <div class="hero-specs">
                    <div class="spec-item">
                        <span class="spec-number">30W</span>
                        <span class="spec-label">MAX OUTPUT POWER</span>
                    </div>
                    <div class="spec-item">
                        <span class="spec-number">1000mAh</span>
                        <span class="spec-label">BATTERY CAPACITY</span>
                    </div>
                    <div class="spec-item">
                        <span class="spec-number">ERGONOMIC</span>
                        <span class="spec-label">AIRFLOW CONTROL</span>
                    </div>
                    <div class="spec-item">
                        <span class="spec-number">RGB</span>
                        <span class="spec-label">BATTERY INDICATOR</span>
                    </div>
                </div>
                <p class="hero-description">
                    Featuring the latest premium texture technology, our flagship product delivers a distinctive tactile experience. With Maximum Output Power of 30W, equipped with 1000mAh Battery, and compatibility with the entire premium series, it promises high performance and delivers an extreme experience.
                </p>
            </div>
            <div class="hero-image">
                <img src="https://via.placeholder.com/500x600/2D3748/FFFFFF?text=Product+Hero" alt="Premium Product" class="product-hero-img">
            </div>
        </div>
    </section>

    <!-- Color Variants Section -->
    <section class="color-variants">
        <div class="container">
            <h2 class="section-title">DISCOVER THE UNLIMITED<br>ELEGANT MATERIAL FINISH</h2>
            <p class="section-subtitle">TAKE A CLOSER LOOK!</p>
            
            <div class="colors-grid">
                <div class="color-category">
                    <h3>Luxe Collection</h3>
                    <div class="color-row">
                        <div class="color-item" data-color="luxe-brown">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #8B4513, #A0522D);"></div>
                            <span>Luxe Brown</span>
                        </div>
                        <div class="color-item" data-color="luxe-black">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #1a1a1a, #333);"></div>
                            <span>Luxe Black</span>
                        </div>
                    </div>
                </div>

                <div class="color-category">
                    <h3>Graffiti Collection</h3>
                    <div class="color-row">
                        <div class="color-item" data-color="graffiti-blue">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #1E40AF, #3B82F6);"></div>
                            <span>Graffiti Blue</span>
                        </div>
                        <div class="color-item" data-color="graffiti-pink">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #EC4899, #F472B6);"></div>
                            <span>Graffiti Pink</span>
                        </div>
                        <div class="color-item" data-color="graffiti-black">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #111, #2a2a2a);"></div>
                            <span>Graffiti Black</span>
                        </div>
                    </div>
                </div>

                <div class="color-category">
                    <h3>Striped Collection</h3>
                    <div class="color-row">
                        <div class="color-item" data-color="striped-orange">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #EA580C, #FB923C);"></div>
                            <span>Striped Orange</span>
                        </div>
                        <div class="color-item" data-color="striped-grey">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #6B7280, #9CA3AF);"></div>
                            <span>Striped Grey</span>
                        </div>
                        <div class="color-item" data-color="striped-blue">
                            <div class="color-swatch" style="background: linear-gradient(45deg, #0369A1, #0EA5E9);"></div>
                            <span>Striped Blue</span>
                        </div>
                    </div>
                </div>
            </div>

            <div class="product-showcase">
                <img src="https://via.placeholder.com/400x500/4F46E5/FFFFFF?text=Color+Variant" alt="Product Showcase" class="showcase-image">
            </div>
        </div>
    </section>

    <!-- Specifications Section -->
    <section class="specifications">
        <div class="container">
            <div class="spec-grid">
                <div class="spec-card">
                    <div class="spec-number-large">30W</div>
                    <h3>MAXIMUM OUTPUT POWER</h3>
                    <p>*With Premium Refillable Top-Fill 0.4Ω Cartridge</p>
                </div>
                <div class="spec-card">
                    <div class="spec-number-large">1000 mAh</div>
                    <h3>Battery Capacity</h3>
                </div>
                <div class="spec-card">
                    <div class="spec-number-large">2 Days</div>
                    <h3>Usage Per Single Charge</h3>
                    <p>*Data based on 0.8Ω testing from Premium LAB</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features">
        <div class="container">
            <div class="feature-row">
                <div class="feature-content">
                    <h2>SIMPLE & SAFE</h2>
                    <p>With leak-proof Top-Fill Cartridge, usage requires only one step to fill and use. Perfect for beginners, it ensures worry-free experience and delivers satisfying taste with every puff.</p>
                </div>
                <div class="feature-image">
                    <img src="https://via.placeholder.com/400x300/10B981/FFFFFF?text=Simple+%26+Safe" alt="Simple and Safe">
                </div>
            </div>

            <div class="feature-row reverse">
                <div class="feature-content">
                    <h2>HIGH COMPATIBILITY<br>FOR EVERY PREFERENCE</h2>
                    <p>Whether you prefer Freebase or Salt Nicotine e-liquids, and enjoy MTL or RDL experience, everything is ready to assist you.</p>
                    
                    <div class="compatibility-grid">
                        <div class="compat-item">
                            <span class="resistance">0.4Ω</span>
                            <span class="type">RECOMMEND FREEBASE (RDL)</span>
                        </div>
                        <div class="compat-item">
                            <span class="resistance">0.6Ω</span>
                            <span class="type">RECOMMEND FREEBASE (RDL)</span>
                        </div>
                        <div class="compat-item included">
                            <span class="resistance">0.8Ω</span>
                            <span class="type">RECOMMEND NICSALT (MTL)</span>
                            <span class="badge">INCLUDED</span>
                        </div>
                        <div class="compat-item">
                            <span class="resistance">1.2Ω</span>
                            <span class="type">RECOMMEND NICSALT (MTL)</span>
                        </div>
                    </div>
                </div>
                <div class="feature-image">
                    <img src="https://via.placeholder.com/400x300/8B5CF6/FFFFFF?text=High+Compatibility" alt="High Compatibility">
                </div>
            </div>
        </div>
    </section>

    <!-- Product Ecosystem -->
    <section class="ecosystem">
        <div class="container">
            <h2 class="section-title">ALL COMPATIBLE, ALL THE TIME!</h2>
            <p class="section-description">Our flagship product is fully compatible with the entire premium series cartridges. No need for multiple choices - just find what fits you!</p>
            
            <div class="ecosystem-grid">
                <div class="ecosystem-item">
                    <img src="https://via.placeholder.com/200x250/EF4444/FFFFFF?text=Main+Device" alt="Main Device">
                    <h3>FLAGSHIP GO</h3>
                </div>
                <div class="ecosystem-item">
                    <img src="https://via.placeholder.com/200x250/3B82F6/FFFFFF?text=Top+Fill" alt="Top Fill Cartridge">
                    <h3>TOP FILL CARTRIDGE</h3>
                </div>
                <div class="ecosystem-item">
                    <img src="https://via.placeholder.com/200x250/10B981/FFFFFF?text=V2+Cart" alt="V2 Cartridge">
                    <h3>V2 CARTRIDGE</h3>
                </div>
                <div class="ecosystem-item">
                    <img src="https://via.placeholder.com/200x250/F59E0B/FFFFFF?text=Prefilled" alt="Prefilled Cartridge">
                    <h3>PREFILLED CARTRIDGE</h3>
                </div>
            </div>
        </div>
    </section>

    <!-- Comfort Features -->
    <section class="comfort-features">
        <div class="container">
            <div class="comfort-grid">
                <div class="comfort-item">
                    <h3>ENJOY SMOOTH DRAW SENSATION</h3>
                    <h4>PRECISE AIRFLOW CONTROL</h4>
                    <p>*Groove design prevents accidental touch</p>
                    <img src="https://via.placeholder.com/300x200/6366F1/FFFFFF?text=Smooth+Draw" alt="Smooth Draw">
                </div>
                
                <div class="comfort-item">
                    <h3>STANDARD THREE-COLOR BATTERY INDICATOR</h3>
                    <img src="https://via.placeholder.com/300x200/EC4899/FFFFFF?text=Battery+Indicator" alt="Battery Indicator">
                </div>
                
                <div class="comfort-item">
                    <h3>COMFORTABLE IN HAND</h3>
                    <p>Latest premium texture technology, curved design for comfortable grip!</p>
                    <img src="https://via.placeholder.com/300x200/059669/FFFFFF?text=Comfortable+Grip" alt="Comfortable Grip">
                </div>
            </div>
        </div>
    </section>

    <!-- Newsletter Section -->
    <section class="newsletter">
        <div class="container">
            <div class="newsletter-content">
                <h2>Subscribe to our newsletter now to stay updated with the latest news from Premium</h2>
                <form class="newsletter-form">
                    <input type="email" placeholder="Enter your email address" required>
                    <button type="submit">Subscribe</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-contact">
                    <h4>Contact Information</h4>
                    <p>Tel: +1-555-PREMIUM</p>
                    <p>Email: support@premium.com</p>
                    <p>Service Time: Mon-Fri, 9:00 am - 6:30 pm</p>
                    <p>Address: 123 Premium Street, Design City, DC 12345</p>
                </div>
                <div class="footer-social">
                    <h4>FOLLOW US</h4>
                    <div class="social-links">
                        <a href="#" class="social-link">Facebook</a>
                        <a href="#" class="social-link">Instagram</a>
                        <a href="#" class="social-link">Twitter</a>
                        <a href="#" class="social-link">YouTube</a>
                    </div>
                </div>
            </div>
            <div class="footer-disclaimer">
                <p><strong>WARNING:</strong> This is a demonstration website created for design showcase purposes. All content is placeholder text and not intended for actual product promotion or sales. Please consult with professionals for any health-related decisions.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const navToggle = document.querySelector('.nav-toggle');
        const nav = document.querySelector('.nav');
        
        navToggle.addEventListener('click', () => {
            nav.classList.toggle('nav-open');
            navToggle.classList.toggle('active');
        });

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Color variant hover effects
        document.querySelectorAll('.color-item').forEach(item => {
            item.addEventListener('mouseenter', function() {
                const showcaseImage = document.querySelector('.showcase-image');
                const colorData = this.dataset.color;
                // Simulate color change effect
                this.style.transform = 'scale(1.1)';
            });
            
            item.addEventListener('mouseleave', function() {
                this.style.transform = 'scale(1)';
            });
        });

        // Newsletter form submission
        document.querySelector('.newsletter-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = this.querySelector('input[type="email"]').value;
            alert('Thank you for subscribing with email: ' + email);
            this.reset();
        });
    </script>
</body>
</html>
