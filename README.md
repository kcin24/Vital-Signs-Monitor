# Vital Signs Monitor

A Java Swing desktop application for managing people, patients, and recorded vital signs.

## Overview

This project separates its business objects from the desktop interface. The source includes screens for creating and managing person and patient records, recording vital-sign entries, and modifying existing information. The VitalSign model stores a blood-pressure value and a timestamp.

## Application areas

- Person creation, management, and modification.
- Patient creation, management, and modification.
- Vital-sign creation, management, and modification.
- Encounter and patient business objects.
- Shared numeric and string validation helpers.

## Technology

Java, Swing, NetBeans GUI forms, and an Ant-based NetBeans project. The repository includes a lib directory containing third-party JARs; their presence does not imply every library is used by the application.

## Open and run

    git clone https://github.com/kcin24/Vital-Signs-Monitor.git

1. In NetBeans, choose Open Project and select the VitalSigns directory inside the cloned repository.
2. Select a compatible JDK in the project properties and resolve any library references.
3. Build the project before running it.
4. Run the configured main class: userInteface.MainJFrame. The package spelling is intentional here because it matches the existing source.

The original build configuration specifies Java 7 source and target levels. Compatibility with a current JDK has not been verified; newer toolchains may require a tested build-configuration update. No current clean-build result is claimed by this documentation update.

## Source layout

| Path | Responsibility |
|---|---|
| VitalSigns/src/business/ | Person, patient, encounter, vital-sign, directory, and validation classes |
| VitalSigns/src/PersonUI/ | Person-management screens |
| VitalSigns/src/PatientUI/ | Patient and vital-sign screens |
| VitalSigns/src/userInteface/MainJFrame.java | Configured application entry point |
| VitalSigns/nbproject/ | NetBeans project metadata |
| VitalSigns/build.xml | Ant build entry point |
| VitalSigns/lib/ | Bundled third-party libraries |

## Verification checklist

After building in the selected environment, use synthetic records to check person creation, patient creation, vital-sign entry, editing, and invalid-input handling. Confirm that displayed dates and blood-pressure values match the entered records. Test results should be recorded after execution; the presence of bundled testing libraries is not evidence that an automated suite has passed.

## Project scope

An academic desktop application demonstrating Java object modeling, form-based workflows, and separation of business and UI code. It is not presented as a deployed clinical system or an AI application.
