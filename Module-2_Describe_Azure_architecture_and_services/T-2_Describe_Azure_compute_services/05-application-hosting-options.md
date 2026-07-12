# Application Hosting Options (Azure App Service)

**Azure App Service** is an HTTP-based PaaS offering designed for hosting web applications, REST APIs, and mobile back ends. 

## Types of App Services
When you create an App Service, you can host different styles of applications:
*   **Web Apps:** Used to host full traditional web applications. It natively supports rendering web pages and running full-stack logic using modern development runtimes including Node.js, Python, .NET, Java, and Ruby.
*   **API Apps:** Specifically tailored for building and hosting RESTful APIs. It provides built-in support for Swagger (OpenAPI) to easily document your APIs and securely expose your data to other services.
*   **WebJobs:** A feature of Azure App Service that enables you to run a background program or script (like Python, bash, or `.exe` files) in the exact same context as a web app, API app, or mobile app. They can be scheduled to run at specific times or continuously running in the background.

## Key Features
*   **Fully Managed:** Microsoft handles the underlying infrastructure patching, OS updates, and security, allowing you to focus entirely on writing application logic and building platforms.
*   **Autoscaling and High Availability:** App Service can automatically scale your web apps vertically or horizontally based on traffic metrics to ensure consistent performance.
*   **CI/CD Integration:** Integrates seamlessly with version control tools like GitHub Actions and Azure DevOps for continuous integration and continuous deployment. Your live site updates automatically when you push new code to your repository.
*   **Deployment Slots:** Allows you to deploy your code to a "staging" slot for testing. Once verified, you can instantly swap the staging slot with the "production" slot without any downtime for your users.