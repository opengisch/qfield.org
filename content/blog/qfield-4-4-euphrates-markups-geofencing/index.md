---
title: 'QField 4.4 “Euphrates”: Mark this release, it’s a great one'
date: '2026-12-17T00:07:00'
author: 'Mathieu'
description: "A new version of QField has made its way into app stores just in time for the holidays. This one is packed with new features, including some long requested improvements and functionality that open doors to fresh possibilities while in the field."
categories:
  - releases
  - highlights
tags:
  - qfield
  - qgis.org
images:
  - qfield-44-splash.webp
draft: false

---

A new version of QField has made its way into app stores just in time for the holidays. This one is packed with new features, including some long requested improvements and functionality that open doors to fresh possibilities while in the field.

## Main highlights

![](qfield-44-splash.webp)

### Markups

The star of this release is a new **new markup framework allowing users to doodle lines, polygons, and points on top of the map** canvas. These project-bound sketches – called markups in QField – are georeferenced, come with an editable description field, and are always available including on read-only projects and standalone datasets.

Individual markups are regrouped within collections managed in the side dashboard right above the layers tree. They can be toggled on and off and exported to GeoJSON. To know more about this functionality, head over to [the relevant documentation page](https://docs.qfield.org/fieldwork/data-collection/markups/).

### Boosted geofencing

Next up in our queue are two improvements to the preexisting geofencing feature.

On top of the haptic feedback **when trespassing into a prohibited area, audio alerts are now available in the form of a simple alarm sound or an informative speech-driven narrative** relying on the prohibited area’s display name. Both auditory and haptic feedback can be toggled when users and/or administrators are preparing projects in QGIS through the QFieldSync plugin.

![](qfield-geofencing-settings.webp)

In addition, users are now able to **filter the geofencing areas layer allowing for context-driven prohibitions**. This feature comes in super handy when using QField app-wide configurable variables or QFieldCloud details such as @cloud_username and [the brand new] @cloud_teams variables.

### QFieldCloud enhancements

As part of this new version, a ton of energy was poured into improving QFieldCloud attachments upload experience. On top of a number of stability and reliability improvements committed, **users are now able to stay on top of their uploads through a brand new attachments history popup** within the cloud project panel. The popup provides crucial logs of pending and processed uploads with success indicators.

Furthermore, the **project folder view now attaches badges to items reflecting the synchronization status** of project images, generated layout PDFs, markup collections, and more. It’s never been easier to spot content that has yet to be uploaded to QFieldCloud.

![](qfieldcloud-attachments-upload-improvements.webp)

Ever made a feature edit you immediately regretted? We’ve got you covered with this new version. You can now **revert individual local changes made to a cloud project before uploading** your work back to QFieldCloud.

Lastly, a new in-app sign up experience has simplified the registration process. If you have not yet tried QFieldCloud, it’s never been easier to [get your free community account](https://app.qfield.cloud/)!

### Digitizing panel and feature form improvements

Many users have asked for this one: **when starting digitizing, a new panel now shows the name and geometry type of the layer** (or markup collection!) being worked on. Users can easily switch to another layer via its drop-down combo box. Newcomers and longtime users will both find it easier to use.

![](qfield-digitizing-layer-panel.webp)

Onto the feature form, this version offers an array of improvements and interoperability with QGIS including:

- Support for the **unique value editor widget** and the **range editor widget’s dial mode** as well as **user-configurable color editor widget** via the project colors presets;
- Support for **dynamic virtual field values while editing**, taking into account individual attribute value changes;
- Support for **restraining the accepted file types – images, videos, audio clips, and other files – for attachment editor widgets**.
- Support for **generating positioning subtitles while recording video clips** through attachment editor widgets.

### Of course, there’s more

This development cycle has received so many new features it was honestly hard to narrow things down to a few key highlights. Let’s go through a few more items:

- The **3D map view has gained support for conducting measurements** through the dedicated measurement tool and can now **jump to a specific coordinate via the search bar**;
- Frequent travelers will enjoy **new NTRIP settings profiles** making it easy to switch between servers;
- The **QR code scanner now supports the presence of multiple codes within the same captured frame** and allows for users to pick the right code; and
- Ongoing tracking sessions will adopt the color of the associated vector layer symbol.

As always, make sure you [read the full changelog](https://github.com/opengisch/QField/releases/tag/v4.4.0) to keep on top of everything else we’ve not covered here.

## “Euphrates” release name

The Euphrates is the longest river in Western Asia, running some 2,800 km from the Turkish highlands through Syria and Iraq to the sea. Dams and irrigation schemes along its course have changed it in ways that are still being measured: reservoirs lose water to evaporation, salinity has risen in Iraq, and the Mesopotamian Marshes and species like the endangered Euphrates softshell turtle are under pressure. Climate change adds to it, and in 2021 Iraq's Ministry of Water Resources warned that the river could dry out by 2040. The rising reservoirs have also flooded archaeological sites from Zeugma to Jerf el Ahmar, many of them documented in international salvage campaigns just before they went under water.

At OPENGIS.ch, we see the Euphrates as a reminder that understanding a river shared by multiple countries, and everything it holds, starts with careful documentation on the ground, often in places that are remote or sensitive. That is what QField is built for.

Happy field mapping!
