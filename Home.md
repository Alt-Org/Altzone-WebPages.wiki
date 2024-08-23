# Welcome to the Altzone-WebPages wiki!
Welcome to the Altzone-WebPages wiki! Here, you'll find valuable information about our project's structure, development principles, and architectural decisions that help us create scalable and maintainable web pages.

## Project Structure
Our project is built using the [Feature-Sliced Design](https://feature-sliced.design/) methodology, alongside the powerful capabilities of Next.js. This architectural approach allows us to organize our code in a way that is modular, scalable, and easy to maintain.

### Key Principles of Feature-Sliced Design
Feature-Sliced Design promotes the division of a system into layers and segments, which helps in effectively managing the complexity of the project. The key concepts include **Layers**:

* **App**: The core layer of the application, containing global settings, providers, configurations, and entry points. In our setup, the App also serves as the host for the prepared pages, ensuring seamless integration with Next.js routing and rendering.
* **PreparedPages**: Due to our use of Next.js, what would traditionally be the Pages layer in Feature-Sliced Design is referred to as PreparedPages. This layer contains the pre-configured pages that are ready to be rendered, encapsulating specific logic and UI for distinct user screens.
* **Widgets**: Components that combine several features or entities to create reusable UI blocks. These are more complex than simple UI elements and are used to build significant portions of the user interface.
* **Features**: reused implementations of entire product features, i.e. actions that bring business value to the user.
* **Entities**: This layer handles domain-specific entities, such as user models, product data, etc.
* **Shared**: Contains shared resources, utilities, and components that can be reused across different features and layers.


### Layer Communication
By following this structure, we ensure that our codebase remains clean and organized. Each layer is responsible for a specific part of the application, which makes it easier to manage and scale the project as it grows.

It is important to note that in accordance with the principles of Feature-Sliced Design, lower-level modules cannot directly use or depend on higher-level modules. This ensures that the architecture remains modular and that each layer's responsibilities are clearly defined and maintained. For example, a module in the Entities layer should not directly import or depend on a module from the Features or App layers. This separation helps maintain the integrity of the architecture and supports the scalability of the project.

Feel free to explore this wiki for more details on how to work within the Altzone-WebPages project, best practices, and guidelines.