# GLightbox - Modified Version with Div Wrapper Support

This is a modified version of [GLightbox](https://github.com/biati-digital/glightbox) that adds support for `<div>` elements as lightbox triggers.

## Current Version

**3.3.1** - Based on official GLightbox 3.3.1

## What's Different?

The original GLightbox only supports anchors (`<a>`) and images (`<img>`) as trigger elements. This modified version extends support to `<div>` elements, allowing you to use any custom HTML structure as a lightbox trigger.

## Installation

Include the script in your HTML:

```html
<!-- Regular version -->
<script src="glightbox-3.3.1.js"></script>

<!-- OR Minified version -->
<script src="glightbox-3.3.1-min.js"></script>
```

Also include the GLightbox CSS (use the official version from the original repository or CDN):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/glightbox@3.3.1/dist/css/glightbox.min.css">
```

## Usage

### Standard Usage (Links and Images)

Works exactly like the original GLightbox:

```html
<!-- Image link -->
<a href="large-image.jpg" class="glightbox">
  <img src="thumbnail.jpg" alt="Description">
</a>

<!-- Video link -->
<a href="https://www.youtube.com/watch?v=VIDEO_ID" class="glightbox">
  Watch Video
</a>
```

### NEW: Div Wrapper Support

You can now use `<div>` elements with the `data-gl-source` attribute:

```html
<!-- Image in a div -->
<div class="glightbox" data-gl-source="image.jpg" data-glightbox="title: My Image; description: Beautiful photo">
  <div class="custom-card">
    <img src="thumbnail.jpg" alt="Thumbnail">
    <p>Click to view full size</p>
  </div>
</div>

<!-- Video in a div -->
<div class="glightbox" data-gl-source="https://www.youtube.com/watch?v=VIDEO_ID" data-glightbox="title: My Video">
  <div class="video-preview">
    <i class="icon-play"></i>
    <span>Play Video</span>
  </div>
</div>

<!-- Inline content -->
<div class="glightbox" data-glightbox="content: #inline-content; title: Modal Title">
  <button>Open Modal</button>
</div>

<div id="inline-content" style="display: none;">
  <h2>Hidden content to display in lightbox</h2>
  <p>Any HTML content here</p>
</div>
```

### Initialize GLightbox

```javascript
const lightbox = GLightbox({
  selector: '.glightbox',
  touchNavigation: true,
  loop: true,
  autoplayVideos: true
});
```

### HTML and Links in Captions

GLightbox supports full HTML in titles and descriptions, including clickable links:

```html
<!-- Link in description using data-glightbox attribute -->
<a href="image.jpg" class="glightbox" 
   data-glightbox="title: My Photo; description: Visit <a href='https://example.com' target='_blank'>my website</a> for more">
  <img src="thumb.jpg" alt="thumbnail">
</a>

<!-- With div wrapper -->
<div class="glightbox" 
     data-gl-source="image.jpg"
     data-glightbox="title: Beautiful Sunset; description: Photo by <a href='https://photographer.com' target='_blank'>John Doe</a>">
  <img src="thumb.jpg" alt="thumbnail">
</div>

<!-- Using a hidden element for complex HTML descriptions -->
<a href="image.jpg" class="glightbox" data-glightbox="description: .my-description">
  <img src="thumb.jpg" alt="thumbnail">
</a>

<div class="my-description" style="display: none;">
  <p>This is a beautiful photo captured during sunset.</p>
  <p>
    <a href="https://gallery.example.com" target="_blank">View full gallery</a> | 
    <a href="mailto:info@example.com">Contact photographer</a>
  </p>
</div>
```

**Tips:**
- Use single quotes inside double quotes (or vice versa) for inline HTML
- For complex HTML with multiple elements, use a hidden div with class selector
- Add `target="_blank"` to links to open them in new tabs
- All links in descriptions are fully clickable in the lightbox

## Configuration

All original GLightbox configuration options are supported. See the [official documentation](https://github.com/biati-digital/glightbox#options) for complete options.

```javascript
const lightbox = GLightbox({
  selector: '.glightbox',
  touchNavigation: true,
  loop: true,
  autoplayVideos: true,
  openEffect: 'zoom',
  closeEffect: 'zoom',
  cssEfects: {
    fade: { in: 'fadeIn', out: 'fadeOut' },
    zoom: { in: 'zoomIn', out: 'zoomOut' }
  }
});
```

## Key Features

✅ Support for `<div>` elements as lightbox triggers  
✅ All original GLightbox features  
✅ Images, videos, iframes, inline content, and AJAX  
✅ Fully responsive  
✅ Touch/swipe navigation  
✅ Keyboard navigation  
✅ Zoom functionality  
✅ Gallery mode  

## File Sizes

- **glightbox-3.3.1.js**: 108KB (uncompressed)
- **glightbox-3.3.1-min.js**: 56KB (minified)

## Credits

- Original GLightbox by [Biati Digital](https://github.com/biati-digital/glightbox)

## License

MIT License (same as original GLightbox)

## Version History

### 3.3.1 (February 2026)
- Initial release with div wrapper support
- Based on GLightbox 3.3.1
