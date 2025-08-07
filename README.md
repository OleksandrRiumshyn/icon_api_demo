# Icon API demo

This repository contains a Drupal 11 site that provides an icon management system. The Icon API allows you to integrate and manage various icon libraries (Material Symbols, Flowbite, Drupal, and custom SVG icons) in a unified way within your Drupal site.

## Installation

Follow these steps to install the site from existing configuration:

### 1. Clone the repository

```bash
git clone git@github.com:OleksandrRiumshyn/icon_api_demo.git
cd icon_api_demo
```

### 2. Init project
```bash
fin init
```
This command will:
- Install dependencies
- Create the required database tables
- Import the configuration from the `config/sync` directory
- Set up a new admin user (`admin:password`)

### 5. Access the site

Once the installation is complete, you can access the site:

```bash
fin drush uli
```
or using ```admin:password```

This command will generate a one-time login link for the admin user.

## Using the Icon API

After installation, you can use the icons in your Drupal site:

1. Navigate to the Appearance section in the admin interface
2. The icons from the enabled icon provider modules will be available for use in supported contexts
3. You can use icons in:
   - Blocks
   - Menu items
   - Content with the CKEditor integration
   - Programmatically in your custom modules and themes

For developers, you can reference icons in your Twig templates using:

```twig
{{ drupal_icon('icon-name', 'provider-name', {'attributes': {'class': ['additional-class']}}) }}
```

## Available Modules

This project includes the following custom modules:

- **UI Icons** - A base [module](https://www.drupal.org/project/ui_icons) for icon management
- **UI Icons Material** - Provides [Material Symbols](https://fonts.google.com/icons) icons
- **UI Icons Flowbite** - Provides [Flowbite](https://flowbite.com/icons/) icons
- **UI Icons Drupal** - Provides Drupal's built-in icons
- **UI Icons Custom SVG** - Allows using custom SVG icons

Each icon provider module has its own installation requirements. Check the README.md file in each module's directory for specific instructions on setting up the icon libraries.
More examples can be found here [here](https://gitlab.com/ui-icons/ui-icons-example/-/tree/main?ref_type=heads)
