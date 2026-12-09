# Blazor RTE Mail Merge

A minimal Blazor sample demonstrating mail-merge capabilities using a [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) component. This repository contains a small example application that shows how templates and data can be combined to produce personalized documents from within a Blazor UI.

## Overview

This sample illustrates the common mail-merge workflow in a Blazor application: define a template in a rich-text editor, provide a simple data source, and generate merged output for preview or export. The project is intended as a starting point for integrating mail-merge features into Blazor pages and for learning how template content and data can be programmatically combined.

## Features

- **Mail merge integration** - Demonstrates how to generate personalized documents by merging Rich Text Editor templates with dynamic data.
- **Template-based content generation** - Creates customized content using predefined placeholders and data-bound values.
- **Dynamic data population** - Replaces merge fields with user, customer, employee, or business-specific information at runtime.
- **Personalized document creation** - Generates tailored letters, emails, invoices, certificates, and reports from a single template.
- **Rich text formatting preservation** - Maintains text styles, fonts, tables, lists, and other formatting elements during the mail merge process.
- **Automated document generation** - Reduces manual effort by creating multiple personalized documents from a common content template.
- **Data-driven content management** - Enables content customization based on records retrieved from databases, services, or application models.
- **Improved productivity** - Streamlines large-scale document creation workflows through automated field replacement.
- **Syncfusion Rich Text Editor integration** - Showcases mail merge capabilities integrated with the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`MailMergesample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`MailMergesample.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## References

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/mail-merge?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/mail-merge)
