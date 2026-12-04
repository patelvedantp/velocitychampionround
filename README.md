# Velocity

Velocity is a web optimization platform designed for schools to reduce bandwidth consumption, minimize distractions, and maintain access to useful online resources. It transforms external websites into lightweight, readable versions while preserving essential content.

## Running the Project

### Live Demo

Access Velocity directly through:

https://velocity.vedant7255.workers.dev/

No installation or additional software is required.

### Self-Hosting

1. Create a Cloudflare account.
2. Navigate to **Workers & Pages**.
3. Create a new Cloudflare Worker.
4. Replace the default Worker code with the project's Worker code.
5. Create a D1 database named `approval`.
6. Connect the database to the Worker using the binding name `DB`.
7. Initialize the database using the required project schema.
8. Deploy the Worker and open its generated URL.

## Functionality

### Website Optimization

Users can enter a website URL to generate a lightweight version of the original webpage. Velocity reduces unnecessary resources while maintaining essential information.

### Resource Reduction

Velocity reduces bandwidth consumption by removing or limiting:

- Unnecessary JavaScript
- Advertisements and tracking elements
- Decorative images and logos
- Unnecessary HTML elements
- Resource-intensive interactive components

Important content, such as diagrams, maps, articles, and hyperlinks, is preserved where possible.

### Website Approval System

A Cloudflare D1 database stores website information, including:

- Website ID and domain
- Website category
- Approval status and reason
- Timestamps
- Bandwidth and resource usage statistics

### Customization

Users can customize their browsing experience through:

- Color themes
- Background colors
- Text colors
- Font styles

### Website Navigation

Users can navigate between supported webpages through the optimized browsing interface without repeatedly returning to the homepage.

### API Integration

Velocity uses API endpoints to communicate with its backend, retrieve website information, and manage stored records.

## Technologies Used

- **Cloudflare Workers:** Serverless backend and website processing.
- **Cloudflare HTMLRewriter:** HTML transformation and content filtering.
- **Cloudflare D1:** Website approval records and resource statistics.
- **HTML, CSS, and JavaScript:** User interface and customization.
- **Fetch API:** Retrieval of external website content.

## Limitations

- Websites requiring authentication may not function correctly.
- JavaScript-dependent applications may lose interactive functionality.
- Some websites restrict external requests.
- Internet connectivity is required.
- Resource reduction varies depending on the original website.
