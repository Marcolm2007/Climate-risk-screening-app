# Climate Risk Screening App

## Friendly Testing Guide

Thank you for helping test the Climate Risk Screening App prototype.

Your feedback will help improve the usability, reliability and functionality of the application before wider release.

This is not a formal assessment. If something appears confusing or does not work as expected, please mak a note of it.

## Before you begin

Please ensure:

- You are using the latest versionof the GitHub repository.
- All required raster datasets have been copied to the correct folders.
- The app starts without errors.
- Internet access is not required once the app is running.

## Starting the application

1. Open the project in RStudio.
2. Open app.R.
3. Click Run App.
4. Wait for the application to load completely.

## Suggested testing workflow

### 1. Load an Area of Interest (AOI)

Test each available method where possible.

#### Upload polygon

- Upload a GeoPackage, Shapefile or other supported polygon.
- Confirm the polygon appears correctly on the map.
- Ensure it becomes the active AOI.

#### Draw polygon

- Select Draw Polygon.
- Draw a polygon on the map.
- Finish by clicking the first point.
- Confirm the polygon becomes the active AOI.
- Try clearing the polygon and drawing another.

#### Point and Buffer

- Select Point and Buffer.
- Click on the map.
- Test several buffer distances.
- Confirm the generated buffer is used as the active AOI.

#### Jambongan Test AOI

- Load the built-in test AOI.
- Confirm it loads successfully.

## Test different climate variables

Where available, test several variables including:

- Maximum Temperature
- Fire Probability
- Conse
