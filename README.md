# Anurag Luitel - Data Science Portfolio

A professional, interactive portfolio website showcasing data science skills, projects, and experience. Built with Flask, featuring modern animations, responsive design, and SEO optimization.

## 📁 Project Structure

```
portfolio/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── Procfile              # Heroku deployment configuration
├── README.md             # This documentation file
├── static/
│   ├── style.css         # Main stylesheet with animations
│   └── resume.pdf        # User's resume for download
└── templates/
    ├── index.html        # Main portfolio page
    ├── 404.html          # 404 error page
    └── 500.html          # 500 error page
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Git (for version control)

### Local Development Setup

1. **Clone and navigate**:
   ```bash
   cd portfolio
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv venv
   venv\Scripts\activate  # Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Create a .env file (optional)**:
   - Add `SECRET_KEY`, `DEBUG`, `HOST`, and `PORT` as needed for local configuration
   - The app uses `python-dotenv` to load environment variables from `.env`

5. **Run the application**:
   ```bash
   python app.py
   ```

5. **Open in browser**:
   - Visit: http://127.0.0.1:5000

## 📋 Code Documentation

### app.py - Main Application

```python
from flask import Flask, render_template, request, flash, redirect, url_for
import os
import logging
from dotenv import load_dotenv

# Load environment variables from .env
load_dotenv()

# Initialize Flask application
app = Flask(__name__)

# Set secret key for session management (uses environment variable or default)
app.secret_key = os.environ.get('SECRET_KEY', 'dev-secret-key')

# Configure logging for debugging and monitoring
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Route for homepage - renders the main portfolio template
@app.route("/")
def home():
    return render_template("index.html")

# Route for contact form submission (POST only)
@app.route("/contact", methods=["POST"])
def contact():
    if request.method == "POST":
        # Extract form data
        name = request.form.get("name")
        email = request.form.get("email")
        message = request.form.get("message")
        
        # Log the contact attempt (in production, send email/save to DB)
        logger.info(f"Contact form submitted: {name}, {email}, {message}")
        
        # Show success message to user
        flash("Thank you for your message! I'll get back to you soon.")
        
        # Redirect back to homepage
        return redirect(url_for("home"))

# Error handler for 404 (Page Not Found) errors
@app.errorhandler(404)
def page_not_found(e):
    return render_template("404.html"), 404

# Error handler for 500 (Internal Server Error) errors
@app.errorhandler(500)
def internal_error(e):
    return render_template("500.html"), 500

# Main execution block - runs when script is executed directly
if __name__ == "__main__":
    # Get configuration from environment variables or use defaults
    host = os.environ.get('HOST', '127.0.0.1')  # Default to localhost
    port = int(os.environ.get('PORT', 5000))   # Default port 5000
    debug = os.environ.get('DEBUG', 'True').lower() == 'true'  # Debug mode
    
    # Start the Flask development server
    app.run(host=host, port=port, debug=debug)
```

### Key Features Explained

#### 1. **Flask Application Setup**
- Uses Flask web framework for Python
- Configures secret key for secure sessions
- Sets up logging for monitoring application activity

#### 2. **Routing System**
- `@app.route("/")`: Homepage displaying portfolio
- `@app.route("/contact", methods=["POST"])`: Handles contact form submissions
- Error handlers for 404 and 500 errors

#### 3. **Contact Form Processing**
- Extracts name, email, message from form
- Logs submissions for tracking
- Shows flash message to user
- Redirects to prevent form resubmission

#### 4. **Environment Configuration**
- Supports environment variables for production deployment
- Defaults to development settings when not specified

### templates/index.html - Main Portfolio Page

#### HTML Structure
- **Head Section**: Meta tags, CSS/JS links, favicon, schema markup
- **Header**: Navigation, title, social links
- **Hero Section**: Introduction, call-to-action buttons
- **Achievements**: Key statistics display
- **About/Skills/Projects/Education**: Toggleable content sections
- **Contact**: Contact information and form
- **Footer**: Copyright notice

#### Key Features
- **Responsive Design**: Mobile-friendly layout
- **Animations**: AOS (Animate On Scroll) library integration
- **Interactive Elements**: Toggleable sections, smooth scrolling
- **SEO Optimization**: Meta tags, schema markup, semantic HTML

### static/style.css - Styling

#### CSS Architecture
- **Variables**: Consistent color scheme (#1565c0 blue theme)
- **Responsive Grid**: Flexbox and CSS Grid layouts
- **Animations**: Keyframe animations for floating elements, gradients
- **Typography**: Professional fonts, proper hierarchy

#### Key Sections
- **Body**: Animated gradient background
- **Header**: Fixed navigation with social links
- **Hero**: Two-column layout with image and text
- **Sections**: Card-based design with hover effects
- **Footer**: Fixed bottom-left positioning

### JavaScript Functionality

#### Navigation Toggle System
```javascript
// Smooth scrolling with section toggling
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = this.getAttribute('href');
        const element = document.querySelector(target);
        
        // Toggle visibility
        if (element.style.display === 'block') {
            element.style.display = 'none';
        } else {
            element.style.display = 'block';
            element.scrollIntoView({ behavior: 'smooth' });
        }
    });
});
```

#### Interactive Features
- **Section Toggling**: Click navigation to show/hide content
- **Smooth Scrolling**: Animated page navigation
- **Form Validation**: HTML5 form validation
- **Responsive Behavior**: Adapts to screen sizes

## 🎨 Design Features

### Visual Elements
- **Color Scheme**: Professional blue (#1565c0) with gradients
- **Typography**: Segoe UI font family
- **Icons**: Font Awesome icon library
- **Animations**: Floating data science emojis, gradient backgrounds

### User Experience
- **Progressive Disclosure**: Content revealed on demand
- **Intuitive Navigation**: Clear section toggling
- **Fast Loading**: Optimized assets and minimal dependencies
- **Accessibility**: Semantic HTML, alt texts, keyboard navigation

## 📊 Content Sections

### Always Visible
- **Header**: Branding and navigation
- **Hero Section**: Professional introduction
- **Achievements**: Key metrics display
- **Testimonials**: Social proof
- **Blog**: Latest updates
- **Footer**: Copyright

### Toggleable Sections
- **About**: Personal background and goals
- **Skills**: Technical competencies
- **Projects**: Portfolio of work
- **Education**: Academic credentials
- **Contact**: Contact information and form

## 🚀 Deployment

### Heroku Deployment
1. Create Heroku account
2. Install Heroku CLI
3. Deploy:
   ```bash
   heroku create your-portfolio-name
   git push heroku main
   ```
4. Site live at: `https://your-portfolio-name.herokuapp.com`

### Environment Variables
- `SECRET_KEY`: Flask session security
- `HOST`: Server host (0.0.0.0 for production)
- `PORT`: Server port (assigned by Heroku)
- `DEBUG`: Debug mode (False for production)

## 🔧 Customization Guide

### Adding New Projects
1. Edit `templates/index.html`
2. Add new `.card` div in projects section
3. Include title, description, and icon

### Updating Skills
1. Modify skills grid in `index.html`
2. Add new `.skill-item` with icon and description

### Changing Colors
1. Update CSS variables in `style.css`
2. Modify color values consistently

### Adding Blog Posts
1. Add new `.blog-post` in blog section
2. Include title, content, and date

## 📈 Performance Optimizations

- **Minified CSS**: Clean, optimized stylesheets
- **Lazy Loading**: Images load as needed
- **CDN Resources**: External libraries from CDNs
- **Caching**: Browser caching for static assets
- **Compression**: Gzip compression enabled

## 🐛 Troubleshooting

### Common Issues
- **Port 5000 busy**: Change port in environment
- **Static files not loading**: Check file paths
- **Form not submitting**: Verify Flask routes

### Debug Mode
- Set `DEBUG=True` for development
- Check console for JavaScript errors
- Monitor Flask logs for server issues

## 📚 Technologies Used

- **Backend**: Python Flask
- **Frontend**: HTML5, CSS3, JavaScript
- **Styling**: Custom CSS with animations
- **Icons**: Font Awesome
- **Animations**: AOS (Animate On Scroll)
- **Deployment**: Heroku/GitHub Pages ready

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

For questions or issues:
- Email: anuragluitel223@gmail.com
- LinkedIn: https://www.linkedin.com/feed/
- GitHub Issues: Create an issue in this repository
#### 1. **Flask Application Setup**
- Uses Flask web framework for Python
- Configures secret key for secure sessions
- Sets up logging for monitoring application activity

#### 2. **Routing System**
- `@app.route("/")`: Homepage displaying portfolio
- `@app.route("/contact", methods=["POST"])`: Handles contact form submissions
- Error handlers for 404 and 500 errors

#### 3. **Contact Form Processing**
- Extracts name, email, message from form
- Logs submissions for tracking
- Shows flash message to user
- Redirects to prevent form resubmission

#### 4. **Environment Configuration**
- Supports environment variables for production deployment
- Defaults to development settings when not specified

### templates/index.html - Main Portfolio Page

#### HTML Structure
- **Head Section**: Meta tags, CSS/JS links, favicon, schema markup
- **Header**: Navigation, title, social links
- **Hero Section**: Introduction, call-to-action buttons
- **Achievements**: Key statistics display
- **About/Skills/Projects/Education**: Toggleable content sections
- **Contact**: Contact information and form
- **Footer**: Copyright notice

#### Key Features
- **Responsive Design**: Mobile-friendly layout
- **Animations**: AOS (Animate On Scroll) library integration
- **Interactive Elements**: Toggleable sections, smooth scrolling
- **SEO Optimization**: Meta tags, schema markup, semantic HTML

### static/style.css - Styling

#### CSS Architecture
- **Variables**: Consistent color scheme (#1565c0 blue theme)
- **Responsive Grid**: Flexbox and CSS Grid layouts
- **Animations**: Keyframe animations for floating elements, gradients
- **Typography**: Professional fonts, proper hierarchy

#### Key Sections
- **Body**: Animated gradient background
- **Header**: Fixed navigation with social links
- **Hero**: Two-column layout with image and text
- **Sections**: Card-based design with hover effects
- **Footer**: Fixed bottom-left positioning

### JavaScript Functionality

#### Navigation Toggle System
```javascript
// Smooth scrolling with section toggling
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = this.getAttribute('href');
        const element = document.querySelector(target);
        
        // Toggle visibility
        if (element.style.display === 'block') {
            element.style.display = 'none';
        } else {
            element.style.display = 'block';
            element.scrollIntoView({ behavior: 'smooth' });
        }
    });
});
```

#### Interactive Features
- **Section Toggling**: Click navigation to show/hide content
- **Smooth Scrolling**: Animated page navigation
- **Form Validation**: HTML5 form validation
- **Responsive Behavior**: Adapts to screen sizes

## 🎨 Design Features

### Visual Elements
- **Color Scheme**: Professional blue (#1565c0) with gradients
- **Typography**: Segoe UI font family
- **Icons**: Font Awesome icon library
- **Animations**: Floating data science emojis, gradient backgrounds

### User Experience
- **Progressive Disclosure**: Content revealed on demand
- **Intuitive Navigation**: Clear section toggling
- **Fast Loading**: Optimized assets and minimal dependencies
- **Accessibility**: Semantic HTML, alt texts, keyboard navigation

## 📊 Content Sections

### Always Visible
- **Header**: Branding and navigation
- **Hero Section**: Professional introduction
- **Achievements**: Key metrics display
- **Testimonials**: Social proof
- **Blog**: Latest updates
- **Footer**: Copyright

### Toggleable Sections
- **About**: Personal background and goals
- **Skills**: Technical competencies
- **Projects**: Portfolio of work
- **Education**: Academic credentials
- **Contact**: Contact information and form

## 🚀 Deployment

### Heroku Deployment
1. Create Heroku account
2. Install Heroku CLI
3. Deploy:
   ```bash
   heroku create your-portfolio-name
   git push heroku main
   ```
4. Site live at: `https://your-portfolio-name.herokuapp.com`

### Environment Variables
- `SECRET_KEY`: Flask session security
- `HOST`: Server host (0.0.0.0 for production)
- `PORT`: Server port (assigned by Heroku)
- `DEBUG`: Debug mode (False for production)

## 🔧 Customization Guide

### Adding New Projects
1. Edit `templates/index.html`
2. Add new `.card` div in projects section
3. Include title, description, and icon

### Updating Skills
1. Modify skills grid in `index.html`
2. Add new `.skill-item` with icon and description

### Changing Colors
1. Update CSS variables in `style.css`
2. Modify color values consistently

### Adding Blog Posts
1. Add new `.blog-post` in blog section
2. Include title, content, and date

## 📈 Performance Optimizations

- **Minified CSS**: Clean, optimized stylesheets
- **Lazy Loading**: Images load as needed
- **CDN Resources**: External libraries from CDNs
- **Caching**: Browser caching for static assets
- **Compression**: Gzip compression enabled

## 🐛 Troubleshooting

### Common Issues
- **Port 5000 busy**: Change port in environment
- **Static files not loading**: Check file paths
- **Form not submitting**: Verify Flask routes

### Debug Mode
- Set `DEBUG=True` for development
- Check console for JavaScript errors
- Monitor Flask logs for server issues

## 📚 Technologies Used

- **Backend**: Python Flask
- **Frontend**: HTML5, CSS3, JavaScript
- **Styling**: Custom CSS with animations
- **Icons**: Font Awesome
- **Animations**: AOS (Animate On Scroll)
- **Deployment**: Heroku/GitHub Pages ready

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

For questions or issues:
- Email: anuragluitel223@gmail.com
- LinkedIn: https://www.linkedin.com/feed/
- GitHub Issues: Create an issue in this repository

---

**Built with ❤️ by Anurag Luitel | Data Science Enthusiast**

## Contact

Anurag Luitel - anuragluitel223@gmail.com
