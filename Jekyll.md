# Dharma3D Website Conversion Plan: HTML to Jekyll/Markdown

## Current Structure Analysis
The current website appears to be a Joomla-based site that was copied using HTTrack. The main content is in the `dharma.crc.nd.edu` directory, with the following key components:

- **Static assets**: Images in the `/images` directory
- **Templates**: Styling and layout in `/templates`
- **Content pages**: HTML files in various subdirectories of `/index.php/`
- **Homepage**: Main content in `/dharma.crc.nd.edu/index.html`

## Jekyll Implementation Plan

### 1. Create Jekyll Basic Structure

```
dharma3d.github.io/
├── _config.yml
├── _includes/
│   ├── footer.html
│   ├── header.html
│   ├── navigation.html
│   └── head.html
├── _layouts/
│   ├── default.html
│   ├── page.html
│   ├── post.html
│   └── home.html
├── _posts/
│   └── news items will go here
├── _data/
│   ├── navigation.yml
│   └── projects.yml
├── _pages/
│   ├── about.md
│   ├── projects.md
│   ├── publications.md
│   ├── visualization.md
│   └── news.md
├── _projects/
│   ├── roman-forum.md
│   ├── vatican.md
│   ├── taj-mahal.md
│   └── etc.
├── assets/
│   ├── css/
│   ├── js/
│   └── images/ (migrated from current site)
├── .gitignore
└── index.md
```

### 2. Jekyll Configuration

Create `_config.yml` with:

```yaml
# Site settings
title: D.H.A.R.M.A.
subtitle: Digital Historic Architectural Research and Material Analysis
email: your-email@example.com
description: >-
  DHARMA (Digital Historic Architectural Research and Material Analysis) conducts architectural documentation 
  and visualization of World Heritage sites.
baseurl: ""
url: "https://dharma3d.github.io"

# Build settings
markdown: kramdown
plugins:
  - jekyll-feed
  - jekyll-seo-tag
  - jekyll-sitemap

# Collections
collections:
  projects:
    output: true
    permalink: /:collection/:name/
  pages:
    output: true
    permalink: /:name/

# Default front matter
defaults:
  - scope:
      path: ""
      type: "pages"
    values:
      layout: "page"
  - scope:
      path: ""
      type: "posts"
    values:
      layout: "post"
  - scope:
      path: ""
      type: "projects"
    values:
      layout: "project"
  - scope:
      path: ""
    values:
      layout: "default"
```

### 3. Migrate Template Structure

1. **Create Base Layout**:
   - Analyze the current Joomla template in `/templates/protostar-dharma/`
   - Extract main components into Jekyll layouts and includes
   - Preserve branding, color scheme, and visual identity

2. **Recreate Navigation**:
   - Create `_data/navigation.yml` to define the site navigation
   - Implement navigation in `_includes/navigation.html`

3. **Style Migration**:
   - Copy and adapt CSS from `/templates/protostar-dharma/css/template.css`
   - Optimize for Jekyll using Sass/SCSS if needed

### 4. Content Migration

1. **Homepage**:
   - Convert `index.html` content to Markdown in `index.md`
   - Preserve the key sections: recent publications, news, projects

2. **About Section**:
   - Convert `/index.php/about/introduction.html` to `_pages/about.md`

3. **Projects**:
   - Convert each project page to individual files in `_projects/`
   - Use front matter for metadata (dates, locations, etc.)

4. **Publications**:
   - Convert publications.html to `_pages/publications.md`
   - Consider using data files for publications lists

5. **News & Events**:
   - Convert existing news to Jekyll posts in `_posts/`
   - Format date-based content using Jekyll's built-in post functionality

### 5. Image & Asset Migration

1. Copy all images from `/dharma.crc.nd.edu/images/` to `/assets/images/`
2. Update image references in Markdown files
3. Compress and optimize images for web performance

### 6. SEO & Metadata

1. Implement Jekyll SEO tag plugin
2. Preserve current meta descriptions and tags
3. Create a proper sitemap.xml using Jekyll sitemap plugin

### 7. Special Features

1. **Search functionality**:
   - Implement search using Jekyll plugins or JavaScript solutions
   - Preserve the search bar from the current site

2. **Timeline visualization**:
   - Recreate the project timeline feature on the projects page
   - Consider using JavaScript or a Jekyll plugin

### 8. Testing & Quality Assurance

1. Test site locally using `bundle exec jekyll serve`
2. Verify all links work correctly
3. Ensure mobile responsiveness
4. Check for any missing content or broken references

### 9. Deployment

1. Push to GitHub repository
2. Configure GitHub Pages for the repository
3. Set up custom domain if necessary (currently using dharma3d.github.io)

## Implementation Timeline

1. **Phase 1**: Basic structure, layouts, and styling (1-2 days)
2. **Phase 2**: Homepage and core section content migration (2-3 days)
3. **Phase 3**: Project pages and complex content migration (3-4 days)
4. **Phase 4**: Image optimization and special features (1-2 days)
5. **Phase 5**: Testing, refinement, and deployment (1-2 days)

Total estimated time: 8-13 days

## Additional Recommendations

1. **Content Management**: Jekyll provides a simpler content management workflow using Markdown and Git
2. **Performance**: The new site should load faster due to static generation
3. **Maintainability**: Consider setting up a CMS like Forestry.io or Netlify CMS for non-technical editors
4. **Analytics**: Implement Google Analytics or similar to track site usage
5. **Documentation**: Create documentation for future site maintainers

---

# DHARMA3D Website Jekyll Conversion - Summary & Next Steps

## Completed Work

I've created a basic Jekyll site structure for the DHARMA3D website. The work completed includes:

### 1. Basic Structure
- ✅ Jekyll directory structure created
- ✅ `_config.yml` configured
- ✅ Key layouts created (default, page, post, project, home)
- ✅ Basic includes setup (head, header, navigation, footer)
- ✅ Data files for navigation and projects

### 2. Core Pages
- ✅ Homepage converted to Markdown
- ✅ About page created
- ✅ Projects page with timeline created
- ✅ Publications page converted
- ✅ Visualization page created
- ✅ News & Events section created

### 3. Sample Content
- ✅ Sample project page (Roman Forum)
- ✅ Sample blog post
- ✅ Basic search functionality
- ✅ Styling similar to original site

### 4. Helper Scripts & Files
- ✅ Image copying script
- ✅ Content conversion helper script
- ✅ Deployment script
- ✅ README.md and Migration Guide
- ✅ .gitignore file and Gemfile

## Next Steps

To complete the conversion, the following tasks remain:

### 1. Content Migration
- ❓ Convert remaining project pages (from HTML to Markdown)
- ❓ Create more blog posts for news
- ❓ Add team member pages
- ❓ Set up a 404 page

### 2. Asset Migration
- ❓ Run the image copying script to migrate images
- ❓ Optimize images for web performance
- ❓ Update image references throughout content

### 3. Testing & Refinement
- ❓ Test the site locally with `bundle exec jekyll serve`
- ❓ Verify all links work correctly
- ❓ Test mobile responsiveness
- ❓ Ensure search functionality works properly
- ❓ Check for any missing styles or layout issues

### 4. Technical Enhancements
- ❓ Set up proper search functionality (consider Jekyll Algolia plugin)
- ❓ Add image gallery functionality for project pages
- ❓ Implement responsive navigation for mobile
- ❓ Add social media sharing capabilities
- ❓ Set up Google Analytics or similar tracking

### 5. Deployment
- ❓ Run the deploy script to push to GitHub Pages
- ❓ Set up CNAME configuration if using a custom domain
- ❓ Verify the site works correctly on GitHub Pages
- ❓ Update DNS settings if necessary
- ❓ Create GitHub Actions workflow for automated deployment

## Migration Recommendations

1. **Start with Core Content**: Focus first on migrating the most important content (projects, publications, about) before tackling less critical sections.

2. **Use the Scripts**: The helper scripts provided will streamline the migration process. Use `copy_images.sh` for images and `convert_content.js` for initial HTML-to-Markdown conversion.

3. **Incremental Approach**: Convert and test one section at a time rather than trying to migrate everything at once.

4. **Image Optimization**: While migrating images, take the opportunity to optimize them for web performance (compress, resize, etc.).

5. **Content Updates**: Consider this migration as an opportunity to update outdated content and improve the site organization.

6. **Mobile Responsiveness**: The original site had limited mobile support. Ensure the new Jekyll site is fully responsive.

7. **SEO Improvements**: Add proper meta descriptions, structured data, and other SEO elements during the migration.

## Directory Structure

The new Jekyll site has the following structure:

```
jekyll-dharma3d/
├── _config.yml              # Site configuration
├── _data/                   # Data files for navigation and projects
│   ├── navigation.yml       # Main navigation structure
│   └── projects.yml         # Project information
├── _includes/               # Reusable components
│   ├── footer.html          # Site footer
│   ├── head.html            # HTML head section with meta tags
│   ├── header.html          # Site header with logo
│   └── navigation.html      # Navigation menu
├── _layouts/                # Page templates
│   ├── default.html         # Base layout
│   ├── home.html            # Homepage layout
│   ├── page.html            # Standard page layout
│   ├── post.html            # Blog post layout
│   └── project.html         # Project page layout
├── _pages/                  # Static pages
│   ├── about.md             # About page
│   ├── news.md              # News & Events page
│   ├── projects.md          # Projects listing page
│   ├── publications.md      # Publications page
│   ├── search.md            # Search results page
│   └── visualization.md     # Visualization page
├── _posts/                  # Blog posts
│   └── 2022-03-01-from-pen-to-pixel-publication.md
├── _projects/               # Project pages
│   └── roman-forum.md       # Sample project page
├── assets/                  # Static assets
│   ├── css/                 # Stylesheets
│   │   └── main.css         # Main stylesheet
│   ├── images/              # Images (to be populated)
│   └── js/                  # JavaScript files
│       ├── main.js          # Main JavaScript functions
│       └── search-index.json # Simple search index
├── index.md                 # Homepage
├── Gemfile                  # Ruby dependencies
├── .gitignore               # Git ignore file
├── README.md                # Repository readme
├── MIGRATION_GUIDE.md       # Migration instructions
├── copy_images.sh           # Image migration script
├── convert_content.js       # Content conversion script
└── deploy.sh                # Deployment script
```

## Conclusion

The Jekyll-based site structure is now set up and ready for content migration. The approach leverages Jekyll's strengths in content organization, making the site easier to maintain and update in the future. The migration scripts and guides will help streamline the process of converting the remaining content.

Once completed, the new site will offer several advantages over the original:
- Markdown-based content that's easier to maintain
- Better mobile responsiveness
- Improved performance as a static site
- Simpler deployment through GitHub Pages
- Better content organization through Jekyll collections

I recommend proceeding with the content migration steps outlined in the MIGRATION_GUIDE.md file and using the helper scripts to facilitate the process.