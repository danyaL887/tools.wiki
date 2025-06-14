<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FileMaster Pro - Image & PDF Tools</title>
    <meta name="description" content="Free online image and PDF tools. Compress, convert, edit and optimize your files with our browser-based tools.">
    <meta name="keywords" content="image tools, pdf tools, file conversion, image compressor, pdf converter, free tools">
    <meta name="author" content="FileMaster Pro">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@700;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        :root {
            --primary: #4361ee;
            --secondary: #3f37c9;
            --accent: #4895ef;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4cc9f0;
            --warning: #f72585;
            --gray: #6c757d;
            --border: #dee2e6;
            --card-bg: #ffffff;
            --gradient-start: #4361ee;
            --gradient-end: #3a0ca3;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
            color: var(--dark);
            line-height: 1.6;
            min-height: 100vh;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(to right, var(--gradient-start), var(--gradient-end));
            color: white;
            padding: 1rem 5%;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }
        
        .logo-icon {
            font-size: 2.2rem;
            color: var(--success);
        }
        
        .logo-text {
            font-family: 'Montserrat', sans-serif;
            font-weight: 800;
            font-size: 1.8rem;
            color: white;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 1.8rem;
            flex-wrap: wrap;
        }
        
        nav a {
            color: rgba(255, 255, 255, 0.9);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            font-size: 1.05rem;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        
        nav a:hover {
            color: white;
        }
        
        .auth-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }
        
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: var(--success);
            color: white;
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            border: none;
            font-size: 1rem;
            transition: all 0.3s;
            text-decoration: none;
            gap: 8px;
            text-align: center;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 12px rgba(76, 201, 240, 0.35);
        }
        
        .btn-outline {
            background: transparent;
            border: 2px solid white;
            color: white;
        }
        
        .btn-outline:hover {
            background: white;
            color: var(--primary);
        }
        
        /* Hero Section */
        .hero {
            padding: 5rem 5% 3rem;
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 3rem;
        }
        
        .hero-content {
            flex: 1;
            min-width: 300px;
        }
        
        .hero-image {
            flex: 1;
            min-width: 300px;
            text-align: center;
        }
        
        .hero h1 {
            font-family: 'Montserrat', sans-serif;
            font-size: 3.2rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 1.5rem;
            background: linear-gradient(to right, var(--gradient-start), var(--gradient-end));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: var(--gray);
            margin-bottom: 2rem;
            max-width: 600px;
        }
        
        .hero-buttons {
            display: flex;
            gap: 1.2rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }
        
        .btn-primary {
            background: var(--primary);
            padding: 0.9rem 2.2rem;
            font-size: 1.1rem;
        }
        
        .btn-secondary {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }
        
        .hero-image img {
            max-width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
            transform: perspective(1000px) rotateY(-5deg);
            transition: transform 0.5s;
        }
        
        .hero-image img:hover {
            transform: perspective(1000px) rotateY(0);
        }
        
        /* Tools Section */
        .section {
            max-width: 1400px;
            margin: 0 auto;
            padding: 4rem 5%;
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }
        
        .section-title {
            font-family: 'Montserrat', sans-serif;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--dark);
        }
        
        .section-subtitle {
            font-size: 1.2rem;
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto;
        }
        
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .tool-card {
            background: var(--card-bg);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        
        .tool-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
        }
        
        .tool-icon {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            font-size: 2.5rem;
            height: 120px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .tool-content {
            padding: 1.8rem;
            flex: 1;
            display: flex;
            flex-direction: column;
        }
        
        .tool-content h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }
        
        .tool-content p {
            color: var(--gray);
            margin-bottom: 1.5rem;
            flex: 1;
        }
        
        .tool-card .btn {
            align-self: flex-start;
            background: var(--light);
            color: var(--primary);
            border: 1px solid var(--border);
        }
        
        .tool-card .btn:hover {
            background: var(--primary);
            color: white;
        }
        
        /* Categories */
        .categories {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }
        
        .category-btn {
            background: white;
            border: 2px solid var(--border);
            border-radius: 50px;
            padding: 0.7rem 1.8rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .category-btn:hover, .category-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }
        
        /* Image Compressor Section */
        .compressor-section {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 20px;
            display: none;
        }
        
        .compressor-card {
            background: white;
            border-radius: 12px;
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
            padding: 2rem;
            margin-bottom: 2rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .compressor-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.12);
        }
        
        .card-header {
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .card-header i {
            color: var(--accent);
            font-size: 1.8rem;
        }
        
        .card-header h2 {
            font-size: 1.6rem;
            color: var(--dark);
        }
        
        .upload-area {
            border: 2px dashed var(--border);
            border-radius: 10px;
            padding: 3rem 2rem;
            text-align: center;
            background-color: #fafcff;
            cursor: pointer;
            transition: all 0.3s;
            margin-bottom: 1.5rem;
        }
        
        .upload-area:hover, .upload-area.dragover {
            border-color: var(--accent);
            background-color: rgba(67, 97, 238, 0.03);
        }
        
        .upload-icon {
            font-size: 3.5rem;
            color: var(--accent);
            margin-bottom: 1rem;
        }
        
        .upload-area h3 {
            font-size: 1.4rem;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }
        
        .upload-area p {
            color: var(--gray);
            margin-bottom: 1.5rem;
        }
        
        .controls {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.5rem;
            margin: 2rem 0;
        }
        
        @media (min-width: 768px) {
            .controls {
                grid-template-columns: 1fr 1fr;
            }
        }
        
        .control-group {
            background: #f8fbff;
            padding: 1.5rem;
            border-radius: 10px;
            border: 1px solid var(--border);
        }
        
        .control-group h3 {
            font-size: 1.2rem;
            margin-bottom: 1rem;
            color: var(--dark);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .control-group h3 i {
            color: var(--accent);
        }
        
        .slider-container {
            margin: 1.5rem 0;
        }
        
        .slider-labels {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
            color: var(--gray);
        }
        
        input[type="range"] {
            width: 100%;
            height: 8px;
            -webkit-appearance: none;
            background: linear-gradient(to right, var(--success), var(--accent), var(--warning));
            border-radius: 4px;
            outline: none;
        }
        
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 22px;
            height: 22px;
            background: white;
            border: 2px solid var(--primary);
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
        }
        
        .format-options {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
            flex-wrap: wrap;
        }
        
        .format-option {
            flex: 1;
            min-width: 80px;
        }
        
        .format-option input {
            display: none;
        }
        
        .format-option label {
            display: block;
            text-align: center;
            padding: 0.8rem 0.5rem;
            background: white;
            border: 2px solid var(--border);
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .format-option input:checked + label {
            border-color: var(--primary);
            background: rgba(67, 97, 238, 0.1);
            color: var(--primary);
        }
        
        .results {
            display: none;
            margin-top: 2rem;
        }
        
        .comparison {
            display: grid;
            grid-template-columns: 1fr;
            gap: 2rem;
            margin: 2rem 0;
        }
        
        @media (min-width: 992px) {
            .comparison {
                grid-template-columns: 1fr 1fr;
            }
        }
        
        .image-container {
            text-align: center;
            padding: 1.5rem;
            background: #f8fbff;
            border-radius: 10px;
            border: 1px solid var(--border);
        }
        
        .image-container h4 {
            font-size: 1.1rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }
        
        .image-preview {
            max-width: 100%;
            max-height: 300px;
            border-radius: 8px;
            margin: 0 auto;
            display: block;
        }
        
        .stats {
            display: flex;
            justify-content: space-around;
            margin-top: 1.5rem;
            text-align: center;
        }
        
        .stat {
            padding: 0.5rem;
        }
        
        .stat .value {
            font-size: 1.2rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        .stat .label {
            font-size: 0.9rem;
            color: var(--gray);
        }
        
        .savings {
            background: rgba(76, 201, 240, 0.15);
            border-radius: 8px;
            padding: 0.8rem;
            text-align: center;
            margin-top: 1.5rem;
            border-left: 4px solid var(--success);
        }
        
        .savings .value {
            font-weight: 700;
            font-size: 1.3rem;
            color: var(--success);
        }
        
        .loading {
            display: none;
            text-align: center;
            padding: 2rem;
        }
        
        .spinner {
            width: 50px;
            height: 50px;
            border: 5px solid rgba(67, 97, 238, 0.2);
            border-top: 5px solid var(--primary);
            border-radius: 50%;
            margin: 0 auto 1rem;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .actions {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }
        
        .download-btn {
            background: var(--success);
        }
        
        .download-btn:hover {
            background: #3ab4d9;
        }
        
        .back-btn {
            background: var(--gray);
        }
        
        .back-btn:hover {
            background: #5a6268;
        }
        
        /* Features Section */
        .features {
            background: white;
            border-radius: 20px;
            padding: 4rem;
            margin: 2rem auto;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }
        
        .feature-card {
            text-align: center;
            padding: 2rem;
            border-radius: 15px;
            transition: all 0.3s;
        }
        
        .feature-card:hover {
            background: var(--light);
            transform: translateY(-5px);
        }
        
        .feature-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
            font-size: 2rem;
            color: white;
        }
        
        .feature-card h3 {
            font-size: 1.4rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }
        
        .feature-card p {
            color: var(--gray);
        }
        
        /* Testimonials */
        .testimonials {
            background: linear-gradient(135deg, var(--gradient-start), var(--gradient-end));
            color: white;
            padding: 5rem 5%;
            border-radius: 20px;
            margin: 4rem auto;
            text-align: center;
        }
        
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }
        
        .testimonial-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 2rem;
            text-align: left;
        }
        
        .testimonial-content {
            font-style: italic;
            margin-bottom: 1.5rem;
            position: relative;
        }
        
        .testimonial-content:before {
            content: """;
            font-size: 4rem;
            position: absolute;
            top: -20px;
            left: -10px;
            opacity: 0.2;
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        
        .user-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: var(--accent);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }
        
        .user-details h4 {
            font-weight: 600;
            margin-bottom: 0.2rem;
        }
        
        .user-details p {
            opacity: 0.8;
            font-size: 0.9rem;
        }
        
        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 4rem 5% 2rem;
            margin-top: 4rem;
        }
        
        .footer-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
        }
        
        .footer-col h3 {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            position: relative;
            padding-bottom: 0.8rem;
        }
        
        .footer-col h3:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background: var(--accent);
        }
        
        .footer-col p {
            color: #aaa;
            margin-bottom: 1.5rem;
            line-height: 1.8;
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 0.8rem;
        }
        
        .footer-links a {
            color: #aaa;
            text-decoration: none;
            transition: color 0.3s;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .footer-links a:hover {
            color: var(--accent);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            margin-top: 3rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.95rem;
        }
        
        /* Contact Info */
        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 1rem;
            margin-bottom: 1rem;
        }
        
        .contact-icon {
            font-size: 1.2rem;
            color: var(--accent);
            min-width: 24px;
        }
        
        /* Responsive Adjustments */
        @media (max-width: 992px) {
            .hero {
                flex-direction: column;
                text-align: center;
            }
            
            .hero-content {
                text-align: center;
                display: flex;
                flex-direction: column;
                align-items: center;
            }
            
            .hero-buttons {
                justify-content: center;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .features {
                padding: 2rem;
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                justify-content: center;
            }
            
            .header-container {
                flex-direction: column;
                align-items: center;
            }
            
            .auth-buttons {
                justify-content: center;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero-image {
                order: -1;
            }
            
            .controls {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .auth-buttons {
                width: 100%;
                justify-content: center;
            }
            
            .btn {
                width: 100%;
            }
            
            .features {
                padding: 1.5rem;
            }
        }
        
        /* Advertisement Styles */
        .ad-container {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            margin: 1.5rem 0;
            text-align: center;
            min-height: 90px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid var(--border);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }
        
        .ad-label {
            display: block;
            background: var(--light);
            padding: 0.5rem;
            font-size: 0.85rem;
            color: var(--gray);
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .ad-content {
            padding: 1.5rem;
            color: var(--gray);
            width: 100%;
        }
        
        .ad-content i {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            color: var(--accent);
        }
        
        .ad-title {
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }
        
        .ad-text {
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }
        
        .ad-cta {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 500;
            font-size: 0.9rem;
            transition: all 0.3s;
        }
        
        .ad-cta:hover {
            background: var(--secondary);
        }
        
        /* Ad animation */
        .ad-container {
            animation: fadeIn 0.5s ease-in-out;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-container">
            <a href="#" class="logo">
                <i class="fas fa-tools logo-icon"></i>
                <div class="logo-text">File<span>Master</span>Pro</div>
            </a>
            
            <nav>
                <ul>
                    <li><a href="#" class="home-link"><i class="fas fa-home"></i> Home</a></li>
                    <li><a href="#tools"><i class="fas fa-tools"></i> Tools</a></li>
                    <li><a href="#about"><i class="fas fa-info-circle"></i> About</a></li>
                    <li><a href="#contact"><i class="fas fa-envelope"></i> Contact</a></li>
                </ul>
            </nav>
            
            <div class="auth-buttons">
                <a href="#" class="btn"><i class="fas fa-sign-in-alt"></i> Sign In</a>
                <a href="#" class="btn btn-outline"><i class="fas fa-user-plus"></i> Register</a>
            </div>
        </div>
    </header>
    
    <!-- Homepage Sections -->
    <div id="homepage">
        <!-- Hero Section -->
        <section class="hero">
            <div class="hero-content">
                <h1>Powerful Tools for Your Images & PDFs</h1>
                <p>Transform, optimize, and convert your files with our online toolkit. No installation required - all processing happens in your browser for maximum privacy.</p>
                
                <div class="hero-buttons">
                    <a href="#tools" class="btn btn-primary"><i class="fas fa-bolt"></i> Get Started Free</a>
                    <a href="#" class="btn btn-secondary"><i class="fas fa-play-circle"></i> Watch Demo</a>
                </div>
            </div>
            
            <div class="hero-image">
                <img src="https://images.unsplash.com/photo-1618005198919-d3d4b5a92ead?q=80&w=1000" alt="File tools interface" style="max-width: 100%;">
            </div>
        </section>
        
        <!-- Tools Section -->
        <section class="section" id="tools">
            <div class="section-header">
                <h2 class="section-title">Our Powerful Tools</h2>
                <p class="section-subtitle">Discover our collection of specialized tools for all your image and PDF needs</p>
                
                <div class="categories">
                    <button class="category-btn active">All Tools</button>
                    <button class="category-btn">Image Tools</button>
                    <button class="category-btn">PDF Tools</button>
                    <button class="category-btn">Popular</button>
                </div>
            </div>
            
            <div class="tools-grid">
                <!-- Image Compressor Tool Card -->
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-compress-arrows-alt"></i>
                    </div>
                    <div class="tool-content">
                        <h3>Image Compressor</h3>
                        <p>Reduce image file size without losing quality. Supports JPG, PNG, and WebP formats.</p>
                        <a href="#" class="btn compressor-link">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-exchange-alt"></i>
                    </div>
                    <div class="tool-content">
                        <h3>Image Converter</h3>
                        <p>Convert between various image formats including JPG, PNG, WebP, BMP, and more.</p>
                        <a href="#" class="btn">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-crop"></i>
                    </div>
                    <div class="tool-content">
                        <h3>Image Cropper</h3>
                        <p>Precisely crop images to any dimension. Maintain aspect ratio or customize freely.</p>
                        <a href="#" class="btn">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
                
                <!-- PDF Tools -->
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-file-pdf"></i>
                    </div>
                    <div class="tool-content">
                        <h3>PDF Compressor</h3>
                        <p>Reduce PDF file size while preserving quality. Perfect for email attachments.</p>
                        <a href="#" class="btn">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-file-contract"></i>
                    </div>
                    <div class="tool-content">
                        <h3>PDF Merger</h3>
                        <p>Combine multiple PDF files into a single document. Rearrange pages as needed.</p>
                        <a href="#" class="btn">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-unlock"></i>
                    </div>
                    <div class="tool-content">
                        <h3>PDF Unlocker</h3>
                        <p>Remove password protection from PDFs. Regain access to your documents.</p>
                        <a href="#" class="btn">Use Tool <i class="fas fa-arrow-right"></i></a>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Features Section -->
        <section class="section">
            <div class="features">
                <div class="section-header">
                    <h2 class="section-title">Why Choose FileMaster Pro?</h2>
                    <p class="section-subtitle">We provide the best experience for all your file conversion and optimization needs</p>
                </div>
                
                <div class="features-grid">
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-lock"></i>
                        </div>
                        <h3>100% Secure</h3>
                        <p>All processing happens in your browser. Your files never leave your computer.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-bolt"></i>
                        </div>
                        <h3>Lightning Fast</h3>
                        <p>Optimized algorithms process your files in seconds, not minutes.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-mobile-alt"></i>
                        </div>
                        <h3>Fully Responsive</h3>
                        <p>Access all tools from any device - desktop, tablet, or mobile.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-dollar-sign"></i>
                        </div>
                        <h3>Free to Use</h3>
                        <p>All our essential tools are completely free with no hidden costs.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Testimonials -->
        <section class="section">
            <div class="testimonials">
                <div class="section-header">
                    <h2 class="section-title">What Our Users Say</h2>
                    <p class="section-subtitle">Thousands of satisfied users trust our tools daily</p>
                </div>
                
                <div class="testimonials-grid">
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            "This website saved me hours of work! The PDF to Word converter is incredibly accurate and maintains all formatting perfectly."
                        </div>
                        <div class="user-info">
                            <div class="user-avatar">
                                <i class="fas fa-user"></i>
                            </div>
                            <div class="user-details">
                                <h4>Sarah Johnson</h4>
                                <p>Graphic Designer</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            "I use the image compressor daily for my blog. Reduced my page load times by 60% with no visible quality loss. Amazing tool!"
                        </div>
                        <div class="user-info">
                            <div class="user-avatar">
                                <i class="fas fa-user"></i>
                            </div>
                            <div class="user-details">
                                <h4>Michael Chen</h4>
                                <p>Content Creator</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="testimonial-card">
                        <div class="testimonial-content">
                            "As a student, I constantly need to merge PDFs for assignments. This tool is simple, fast, and completely free. Highly recommended!"
                        </div>
                        <div class="user-info">
                            <div class="user-avatar">
                                <i class="fas fa-user"></i>
                            </div>
                            <div class="user-details">
                                <h4>Emma Rodriguez</h4>
                                <p>University Student</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
    
    <!-- Image Compressor Tool Section -->
    <div id="compressor-tool" class="compressor-section">
        <!-- Top Advertisement -->
        <div class="ad-container">
            <div class="ad-content">
                <div class="ad-label">Advertisement</div>
                <div class="ad-title">Premium Image Tools</div>
                <i class="fas fa-crown"></i>
                <p class="ad-text">Unlock advanced features with our Pro plan</p>
                <a href="#" class="ad-cta">Upgrade Now</a>
            </div>
        </div>
        
        <div class="compressor-card">
            <div class="card-header">
                <i class="fas fa-file-image"></i>
                <h2>Image Compression Tool</h2>
            </div>
            
            <div class="actions" style="margin-bottom: 1.5rem;">
                <button class="btn back-btn" id="backToHome">
                    <i class="fas fa-arrow-left"></i> Back to Tools
                </button>
            </div>
            
            <div class="upload-area" id="dropArea">
                <i class="fas fa-cloud-upload-alt upload-icon"></i>
                <h3>Drag & Drop your image here</h3>
                <p>Supports JPG, PNG, and WebP formats | Max file size: 5MB</p>
                <button class="btn" id="uploadBtn">
                    <i class="fas fa-folder-open"></i> Select Image
                </button>
                <input type="file" id="fileInput" accept="image/*" style="display: none;">
            </div>
            
            <div class="loading" id="loading">
                <div class="spinner"></div>
                <h3>Compressing your image...</h3>
                <p>Please wait while we optimize your file</p>
            </div>
            
            <div class="controls">
                <div class="control-group">
                    <h3><i class="fas fa-sliders-h"></i> Compression Level</h3>
                    <div class="slider-container">
                        <div class="slider-labels">
                            <span>Low (Better Quality)</span>
                            <span>High (Smaller File)</span>
                        </div>
                        <input type="range" id="compressionSlider" min="0" max="100" value="70">
                    </div>
                    <div class="slider-labels">
                        <span id="compressionValue">70% Compression</span>
                        <span>Quality: <span id="qualityValue">65</span>%</span>
                    </div>
                </div>
                
                <div class="control-group">
                    <h3><i class="fas fa-file-export"></i> Output Format</h3>
                    <div class="format-options">
                        <div class="format-option">
                            <input type="radio" name="format" id="formatJpg" value="jpg" checked>
                            <label for="formatJpg">JPG</label>
                        </div>
                        <div class="format-option">
                            <input type="radio" name="format" id="formatPng" value="png">
                            <label for="formatPng">PNG</label>
                        </div>
                        <div class="format-option">
                            <input type="radio" name="format" id="formatWebp" value="webp">
                            <label for="formatWebp">WebP</label>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="results" id="results">
                <div class="comparison">
                    <div class="image-container">
                        <h4>Original Image</h4>
                        <img id="originalPreview" class="image-preview" alt="Original image preview">
                        <div class="stats">
                            <div class="stat">
                                <div class="value" id="originalSize">0 KB</div>
                                <div class="label">File Size</div>
                            </div>
                            <div class="stat">
                                <div class="value" id="originalDimensions">0×0</div>
                                <div class="label">Dimensions</div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="image-container">
                        <h4>Compressed Image</h4>
                        <img id="compressedPreview" class="image-preview" alt="Compressed image preview">
                        <div class="stats">
                            <div class="stat">
                                <div class="value" id="compressedSize">0 KB</div>
                                <div class="label">File Size</div>
                            </div>
                            <div class="stat">
                                <div class="value" id="compressedDimensions">0×0</div>
                                <div class="label">Dimensions</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="savings">
                    <p>You saved <span class="value" id="savingsValue">0 KB</span> (<span id="savingsPercent">0%</span>) with compression!</p>
                </div>
                
                <div class="actions">
                    <button class="btn download-btn" id="downloadBtn">
                        <i class="fas fa-download"></i> Download Compressed Image
                    </button>
                    <button class="btn btn-outline" id="compressAnotherBtn">
                        <i class="fas fa-sync-alt"></i> Compress Another
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Bottom Advertisement -->
        <div class="ad-container">
            <div class="ad-content">
                <div class="ad-label">Sponsored</div>
                <div class="ad-title">Cloud Storage Solution</div>
                <i class="fas fa-cloud"></i>
                <p class="ad-text">Get 100GB secure cloud storage for $2.99/month</p>
                <a href="#" class="ad-cta">Learn More</a>
            </div>
        </div>
    </div>
    
    <!-- Footer -->
    <footer>
        <div class="footer-container">
            <div class="footer-col">
                <h3>FileMaster Pro</h3>
                <p>Your all-in-one solution for image and PDF processing. Free, secure, and easy-to-use tools for everyone.</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-linkedin-in"></i></a>
                </div>
            </div>
            
            <div class="footer-col">
                <h3>Image Tools</h3>
                <ul class="footer-links">
                    <li><a href="#" class="compressor-link"><i class="fas fa-chevron-right"></i> Image Compressor</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> Image Converter</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> Image Resizer</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> Background Remover</a></li>
                </ul>
            </div>
            
            <div class="footer-col">
                <h3>PDF Tools</h3>
                <ul class="footer-links">
                    <li><a href="#"><i class="fas fa-chevron-right"></i> PDF Compressor</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> PDF Merger</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> PDF Splitter</a></li>
                    <li><a href="#"><i class="fas fa-chevron-right"></i> PDF to Word</a></li>
                </ul>
            </div>
            
            <div class="footer-col">
                <h3>Contact Us</h3>
                <ul class="footer-links">
                    <li><a href="mailto:danyalt624@gmail.com"><i class="fas fa-envelope"></i> danyalt624@gmail.com</a></li>
                    <li><a href="tel:+923468663920"><i class="fas fa-phone"></i> +923468663920</a></li>
                    <li><a href="#"><i class="fas fa-map-marker-alt"></i> Chawinda, Pakistan</a></li>
                </ul>
            </div>
        </div>
        
        <div class="copyright">
            &copy; 2023 FileMaster Pro. All rights reserved. | Designed with <i class="fas fa-heart" style="color: var(--accent);"></i>
        </div>
    </footer>
    
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Navigation between homepage and compressor tool
            const homepage = document.getElementById('homepage');
            const compressorTool = document.getElementById('compressor-tool');
            const compressorLinks = document.querySelectorAll('.compressor-link');
            const backToHome = document.getElementById('backToHome');
            const homeLink = document.querySelector('.home-link');
            
            // Show compressor tool when compressor link is clicked
            compressorLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    homepage.style.display = 'none';
                    compressorTool.style.display = 'block';
                    window.scrollTo(0, 0);
                });
            });
            
            // Show homepage when back button or home link is clicked
            backToHome.addEventListener('click', function() {
                compressorTool.style.display = 'none';
                homepage.style.display = 'block';
                window.scrollTo(0, 0);
            });
            
            homeLink.addEventListener('click', function(e) {
                e.preventDefault();
                compressorTool.style.display = 'none';
                homepage.style.display = 'block';
                window.scrollTo(0, 0);
            });
            
            // DOM elements for compression tool
            const dropArea = document.getElementById('dropArea');
            const fileInput = document.getElementById('fileInput');
            const uploadBtn = document.getElementById('uploadBtn');
            const compressionSlider = document.getElementById('compressionSlider');
            const compressionValue = document.getElementById('compressionValue');
            const qualityValue = document.getElementById('qualityValue');
            const resultsSection = document.getElementById('results');
            const loadingSection = document.getElementById('loading');
            const originalPreview = document.getElementById('originalPreview');
            const compressedPreview = document.getElementById('compressedPreview');
            const originalSize = document.getElementById('originalSize');
            const compressedSize = document.getElementById('compressedSize');
            const originalDimensions = document.getElementById('originalDimensions');
            const compressedDimensions = document.getElementById('compressedDimensions');
            const savingsValue = document.getElementById('savingsValue');
            const savingsPercent = document.getElementById('savingsPercent');
            const downloadBtn = document.getElementById('downloadBtn');
            const compressAnotherBtn = document.getElementById('compressAnotherBtn');
            
            // Variables to store image data
            let originalImage = null;
            let originalFileSize = 0;
            let compressedImageData = null;
            let compressedFileSize = 0;
            
            // Compression level mapping (slider value to quality percentage)
            function getQualityFromSlider(sliderValue) {
                // Map 0-100 slider to 95-25 quality range
                return Math.round(95 - (sliderValue * 0.7));
            }
            
            // Update compression info display
            function updateCompressionInfo() {
                const sliderValue = compressionSlider.value;
                const quality = getQualityFromSlider(sliderValue);
                
                compressionValue.textContent = `${sliderValue}% Compression`;
                qualityValue.textContent = quality;
            }
            
            // Initialize compression info
            updateCompressionInfo();
            
            // Event listeners
            compressionSlider.addEventListener('input', updateCompressionInfo);
            
            uploadBtn.addEventListener('click', () => {
                fileInput.click();
            });
            
            fileInput.addEventListener('change', handleFileSelect);
            
            // Drag and drop functionality
            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
                dropArea.addEventListener(eventName, preventDefaults, false);
            });
            
            function preventDefaults(e) {
                e.preventDefault();
                e.stopPropagation();
            }
            
            ['dragenter', 'dragover'].forEach(eventName => {
                dropArea.addEventListener(eventName, highlight, false);
            });
            
            ['dragleave', 'drop'].forEach(eventName => {
                dropArea.addEventListener(eventName, unhighlight, false);
            });
            
            function highlight() {
                dropArea.classList.add('dragover');
            }
            
            function unhighlight() {
                dropArea.classList.remove('dragover');
            }
            
            dropArea.addEventListener('drop', handleDrop, false);
            
            function handleDrop(e) {
                const dt = e.dataTransfer;
                const files = dt.files;
                
                if (files.length) {
                    handleFiles(files);
                }
            }
            
            function handleFileSelect(e) {
                handleFiles(e.target.files);
            }
            
            function handleFiles(files) {
                if (files.length === 0) return;
                
                const file = files[0];
                
                // Check if file is an image
                if (!file.type.match('image.*')) {
                    alert('Please select an image file (JPG, PNG, or WebP)');
                    return;
                }
                
                // Check file size (5MB limit)
                if (file.size > 5 * 1024 * 1024) {
                    alert('File size exceeds 5MB limit. Please select a smaller image.');
                    return;
                }
                
                // Process the image
                processImage(file);
            }
            
            function processImage(file) {
                // Show loading indicator
                loadingSection.style.display = 'block';
                resultsSection.style.display = 'none';
                
                // Store original file size
                originalFileSize = file.size;
                originalSize.textContent = formatFileSize(originalFileSize);
                
                // Create a FileReader to read the image
                const reader = new FileReader();
                
                reader.onload = function(e) {
                    // Create an image element to get dimensions
                    const img = new Image();
                    
                    img.onload = function() {
                        // Store original dimensions
                        originalDimensions.textContent = `${img.width}×${img.height}`;
                        
                        // Display original preview
                        originalPreview.src = e.target.result;
                        originalImage = img;
                        
                        // Compress the image after a short delay to show loading
                        setTimeout(() => {
                            compressImage(img);
                        }, 500);
                    };
                    
                    img.src = e.target.result;
                };
                
                reader.readAsDataURL(file);
            }
            
            function compressImage(img) {
                // Get compression settings
                const sliderValue = compressionSlider.value;
                const quality = getQualityFromSlider(sliderValue);
                const format = document.querySelector('input[name="format"]:checked').value;
                
                // Create a canvas to draw the compressed image
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                
                // Set canvas dimensions to match image
                canvas.width = img.width;
                canvas.height = img.height;
                
                // Draw image on canvas
                ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                
                // Get compressed image data
                let compressedDataUrl;
                
                if (format === 'jpg' || format === 'jpeg') {
                    compressedDataUrl = canvas.toDataURL('image/jpeg', quality / 100);
                } else if (format === 'png') {
                    compressedDataUrl = canvas.toDataURL('image/png');
                } else if (format === 'webp') {
                    compressedDataUrl = canvas.toDataURL('image/webp', quality / 100);
                }
                
                // Calculate compressed file size
                compressedFileSize = Math.round((compressedDataUrl.length * 3) / 4); // Approximate base64 to bytes
                
                // Update UI with compressed image
                compressedPreview.src = compressedDataUrl;
                compressedSize.textContent = formatFileSize(compressedFileSize);
                compressedDimensions.textContent = `${canvas.width}×${canvas.height}`;
                
                // Calculate savings
                const savingsBytes = originalFileSize - compressedFileSize;
                const savingsPercentage = Math.round((savingsBytes / originalFileSize) * 100);
                
                savingsValue.textContent = formatFileSize(savingsBytes);
                savingsPercent.textContent = `${savingsPercentage}%`;
                
                // Store compressed data for download
                compressedImageData = compressedDataUrl;
                
                // Hide loading, show results
                loadingSection.style.display = 'none';
                resultsSection.style.display = 'block';
                
                // Scroll to results
                resultsSection.scrollIntoView({ behavior: 'smooth' });
            }
            
            // Format file size for display
            function formatFileSize(bytes) {
                if (bytes < 1024) return bytes + ' bytes';
                else if (bytes < 1048576) return (bytes / 1024).toFixed(1) + ' KB';
                else return (bytes / 1048576).toFixed(1) + ' MB';
            }
            
            // Download compressed image
            downloadBtn.addEventListener('click', function() {
                if (!compressedImageData) return;
                
                const format = document.querySelector('input[name="format"]:checked').value;
                const link = document.createElement('a');
                link.href = compressedImageData;
                link.download = `compressed-image.${format}`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
            });
            
            // Compress another image
            compressAnotherBtn.addEventListener('click', function() {
                // Reset UI
                fileInput.value = '';
                originalPreview.src = '';
                compressedPreview.src = '';
                resultsSection.style.display = 'none';
                
                // Reset values
                originalSize.textContent = '0 KB';
                compressedSize.textContent = '0 KB';
                originalDimensions.textContent = '0×0';
                compressedDimensions.textContent = '0×0';
                savingsValue.textContent = '0 KB';
                savingsPercent.textContent = '0%';
            });
        });
    </script>
</body>
</html>
***
