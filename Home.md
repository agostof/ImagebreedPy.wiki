# Welcome to the ImagebreedPy wiki!

**Overview**

This codebase aims to implement Python versions of the API calls necessary to carry out image management and analysis capabilities of  ImageBreed, with a focus on extensibility and ease of development.

**Motivation**

This project was born out of a need to make image analysis broadly available to BrAPI-enabled phenotypic databases. The original version of ImageBreed, while very useful, presents several challenges: 
1) Project and field information (breeding metadata) is required in ImageBreed before analysis, excluding other DBMs.
2) Phenotypes extracted can only be managed within ImageBreed.
3) Lacks an API or BrAPI-compatible method for exchanging information with other systems.
4) Adding new types of image related analysis is challenging 
5) Somewhat heavy application. 

Working around the challenges called for separating the image management and analysis, from the phenotype management in order to make the app more like a BrAPP where the only concern is managing images, and the phenotype and other breeding metadata is handled elsewhere (i.e. a BrAPI-enabled database).

Due to the strong dependencies of ImageBreed (legacy) with the BreedBase codebase (ImageBreed is a fork), making the necessary modifications was not trivial. Additionally, image analysis in ImageBreed relied on Python pipelines. These pipelines were initiated by web app workflows and communicated with a Perl+PostgreSQL backend.

Given the strong reliance on Python for [image analysis](https://github.com/solgenomics/DroneImageScripts), the existing facilities for creating APIs in this language, and the available expertise, we decided to focus on developing a more Python-centric codebase. This approach aims to streamline the development process and make it easier to integrate and leverage the wealth of image processing, machine learning, computer vision, and AI libraries available in Python. 

# Project Structure

## Repository Overview

This documentation outlines the structure of the ImageBreedPy repository, aimed at developers for easy navigation and contribution.

### `main/`

Contains the application entry point and global initializations.

- **`app.py`**: Main application script.

### `database/`

Manages database schemas and operations. These are mainly for the ORM models.

- **`db.py`**: Sets up database connection.
- **`db_models.py`**: Defines ORM models for standard database tables.
- **`point_cloud_db_models.py`**: ORM models for point cloud data.

### `image_processing/`

Core directory for image processing functionalities. Examples of functionality include:

- **CNN**: Contains CNN-based image processing scripts.
- **Image Transformations**: For image transformations like rotation, scaling, etc.
  - **ImageContours**: For contour detection and shape analysis.
  - **ImageCropping**: Implements various cropping techniques.
  - **ImageProcess**: Broad image processing tasks like alignment and denoising.
  - **ImageStitching**: For stitching images together.
  - **PointCloudProcess**: Handles point cloud data processing. This needs to be revised, and may be deprecated in future versions.
- **VegetativeIndex**: Calculations of vegetative indices from images.
- **TODO: DOCUMENT THIS!**

### `models/`

Houses data models for various aspects of the application. There are database models and pydantic models for API requests and responses.

- **`analytics_models.py`**, **`imaging_event_models.py`**, etc.: Data structures for application domains. 

### `routers/`

Defines the application's web routes.

- **`api.py`**, **`images.py`**, etc.: Routers for different application functionalities (e.g. `/api/drone_imagery`, `/api/drone_imagery/brighten_image`).

### `services/`

Implements the business logic of the application.

- **`images_service.py`**, **`analytics_service.py`**, etc.: Domain-specific services.

### `site_root/`

Contains frontend static files and templates.

- **`several_files`**: Static files used for Imagebreed.org.

## Development Guidelines

⛔️ **Note**: This a work in progress!!!

- **Adding New Features**: Choose the relevant module for the new feature. If it's image-related, `image_processing/` is likely the place.
- **Bug Fixes and Improvements**: Find the module where the issue resides and follow the project's guidelines for making changes.
- **UI Enhancements**: Work within `site_root` for frontend adjustments. ⛔️ This will need a good amount of work.

Contributors should maintain the existing structure for consistency and readability of the codebase.
