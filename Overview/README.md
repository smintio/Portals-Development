What are Smint.io Portals components?
=====================================

This README.md serves to clarify the general concept of Smint.io Portals components.

Current version of this document is: 2.5.0 (as of 22nd of December, 2026)

1. [Overview](#user-content-overview)
1. [Getting access to the SDKs](#user-content-getting-access-to-the-sdks)
1. [Getting a component into a Smint.io Portals system](#user-content-getting-a-component-into-a-smintio-portals-system)
1. [Smint.io Portals component diagram](#user-content-smintio-portals-component-diagram)
1. [Frontend components](#user-content-frontend-components)
1. [Backend components](#user-content-backend-components)

## Overview

When you create a Smint.io Portals portal, you're not just creating static HTML/JavaScript pages.

Each Smint.io Portals portal is a *fully-fledged portal application* that runs on the *Smint.io Portals component framework*. Each portal consists of numerous *Smint.io Portals components* that can be configured and assembled like a Lego puzzle. The *Smint.io Portals component framework* provides administrators and users with a highly functional portal application that can be *customized to individual customer needs* at any time, without the need to hard-code content into a generic codebase.

Each *Smint.io Portals component* consists of different parts:
- The *Startup* class
- The *Configuration* class
- The component implementation
- Translatable resources (texts, ...)

### The *Startup* class

The *Startup* class of a Smint.io Portals component provides a static entry point into a Smint.io Portals component. It is discovered by the Smint.io Portals component framework at runtime and provides all necessary information we need to instantiate the component, for example:

- The name of the component
- A reference to the *Configuration* class of the component
- References to the translatable resources of the component
- Further component type specific information
- ...

Please note that there is no separate *Startup* class for Smint.io Portals frontend components. Smint.io Portals frontend components contain all the necessary information directly in the component's source code, added as annotations. When a Smint.io Portals frontend component is loaded, the system then generates the frontend component's *Startup* class on the fly.

[Here](../Backend/Connectors/Connector-SharePoint/SharepointConnectorStartup.cs) you find an example of a component's *Startup* class (this one is part of our *Microsoft SharePoint* connector)

### The *Configuration* class

The *Configuration* class of a Smint.io Portals component contains all settings that a user can adjust during component configuration in the Smint.io Portals backend.

When Smint.io Portals instantiates a component, it reads the user provided component configuration from the database and provides the component with a fully initialized instance of the *Configuration* class.

*Every* component has its own *Configuration* class — a connector has one, and so does each data adapter, data processor, identity provider, portal template and resource. Settings do not all have to sit on the connector: a connector's configuration is for what the connector itself needs, and anything only one data adapter interprets — a customer-specific setting, a limit, or a secret that data adapter uses, such as a key for signing links — belongs in that data adapter's own configuration, where it can also differ between the data adapters that share one connector.

All component configurations are stored *encrypted at rest* in the Smint.io database, so credentials, API keys and other secrets an administrator enters into a configuration form are held securely. A saved secret is also never transmitted back for display: an administrator can replace it, but cannot read it out again. Which values are treated that way follows from the property name — see the [backend component annotations](../Backend/docs/smintio-backend-annotations.md#user-content-configuration-is-stored-encrypted).

Please note that there is no separate *Configuration* class for Smint.io Portals frontend components. Smint.io Portals frontend components contain all the necessary information directly in the component's source code, added as annotations. When a Smint.io Portals frontend component is loaded, the system then generates the frontend component's *Configuration* class on the fly.

[Here](../Backend/Connectors/Connector-Picturepark/PictureparkConnectorConfiguration.cs) you find an example of a component's *Configuration* class (this one is part of our *Picturepark* connector)

## Getting access to the SDKs

For each of the Smint.io Portals component types, there is a *Smint.io Portals SDK* that you can use to implement that component type yourself.

Access to the SDKs is restricted. Get in contact with [Smint.io](https://www.smint.io) or [support@smint.io](mailto:support@smint.io) and request access.
Access will be granted to either Smint.io Solution Partners or to all our Smint.io Portals Enterprise plan customers.

You will need an account with Microsoft Visual Studio cloud offerings (Azure DevOps), as the SDKs are hosted there. The credentials an Azure DevOps feed issues expire, so an `npm` command that worked last month can fail with a `401` without anything having changed — on Windows, `vsts-npm-auth -config .npmrc -force` refreshes the token in place. See [when npm cannot authenticate](../Frontend/Legacy/README.md#user-content-when-npm-cannot-authenticate-azure-devops-feeds-on-windows).

That covers reading the SDK. **Publishing your own frontend components is a separate question**, because a built frontend component is an npm package and has to live in an npm registry a Smint.io system can install it from. Smint.io hosts such a registry for itself and for the Solution Partners it works with. If you are building components for a single customer of your own, or you run your own VPC deployment of Smint.io Portals, plan on hosting that registry yourself — see [where your own components are published](../Frontend/Legacy/README.md#user-content-where-your-own-components-are-published). Backend components are not affected: they do not go through npm, and they reach a Smint.io system only through Smint.io in any case.

*This is the single statement of how SDK access works; the frontend and backend guides link here rather than repeating it.*

## Getting a component into a Smint.io Portals system

However you build a component, it has to be registered with Smint.io before a portal can use it, and two things about that are the same for every component type:

- **Your component key is issued by Smint.io.** Component keys are globally unique across the whole platform, much as port numbers are issued by IANA, and they cannot be changed once a portal has been configured against your component. Ask for yours when you *start* the component.
- **Nothing in a component's source decides where it is deployed.** That is decided by the environment configuration of the [publishing tool](../Tools/Portals-SDK-PublishComponent-CLI/Release/) — its `appsettings.<Env>.json` files, one per environment, selected with the `-env` argument. Those files hold credentials: never commit them, and never read values out of them. Ask for the environment by name instead.

What differs is who may deploy, and where:

| | How it reaches a portal |
|---|---|
| **Frontend components** | self-service. You publish the package and register it with the CLI, for the environment you choose — see [publishing a frontend component](../Frontend/Legacy/README.md#user-content-publish-your-custom-frontend-component) |
| **Backend components** | **not self-service.** A backend component runs as trusted server-side code inside the Smint.io platform, so every one of them reaches production through Smint.io, after a code review — see [how a component reaches a Smint.io system](../Backend/docs/smintio-backend-component-delivery.md#user-content-how-a-component-reaches-a-smintio-system) |

## Smint.io Portals component diagram

![Visual representation](./images/components-overview.png "Visual representation")

## Frontend components

Frontend components are built with one of two stacks:

- **[Vue 2](../Frontend/Legacy/)** — the stack of the components Smint.io ships today, with TypeScript,
  Vue.js 2 and Vuetify 2.
- **[Sminted UI](../Frontend/Sminted%20UI/)** — the new stack, with Vue.js 3 and the Sminted UI SDK. It is
  still in the works, so build production components with Vue 2 for now.

Both use the same concepts, described below.

### UI components

The most atomic part of a Smint.io Portal is the *UI component*. A UI component could, for example, be:

- A header bar
- A text block
- A search result display
- And so on

For sure you know this concept also from popular page builders like Wix.

### Page templates

The second level of structure on top of UI components is the *page template*. A page template
defines the structure of a Smint.io Portals page by defining and rendering so-called *slots* (do NOT confuse with Vue.js
slots, which is a completely different concept to Smint.io Portals slots). The typical slots of a page could for example
be:

- Header slot
- Left slot
- Right slot
- Content slot
- Footer slot

## [Backend components](../Backend/)

### Connectors

The purpose of a connector is to provide a way to communicate with an external provider via a client, expose user interface configurations, authentication processing, verify settings and build a translatable meta-model.

Each connector is dedicated to a certain external system, e.g. Microsoft SharePoint or Picturepark.

### Data adapters

Each Smint.io Portals backend or frontend component can tie itself to public API interfaces published by Smint.io Portals data adapters.

This can be done by requesting a data adapter public API interface through the configuration of the Smint.io Portals backend or
UI component.

Data adapters can also define *custom permissions* to facilitate fine-grained access management by the Smint.io Portals administrator.

There are two quite different things you can build here. A *productized* connector and data adapter integrate an external system for
the standard portal experience: they implement the standard interfaces, above all `IAssets`, and the connector describes the external
system's schema as a *meta-model* so that the portal can interpret the data generically. A *custom* connector and data adapter publish
interfaces of their own that only a custom UI component consumes: there the interface itself is the data model, the component
deserializes against a generated TypeScript declaration, and no meta-model is needed at all.

### Data processors

Data processors can hook into data adapter interfaces and/or can use other specific lifecycle hooks of a data adapter, and can then
manipulate the input or the output of data adapter operations.

This can be used for a multitude of creative purposes, e.g., to modify file names when downloading files, or to check specific access
conditions when accessing assets (we use this for our Dynamic Content Routing feature).

### Task handlers

Task handlers work with the *Smint.io Portals task framework* to provide user-defined tasks and state machines to a Smint.io Portals portal.

This can be used, e.g., for approval workflows, or for integrating external state machine states into Smint.io.

### Portal templates

The topmost level of the structure of a Smint.io Portals portal is introduced by the *portal
template*. A portal template combines and configures page templates for a complete portal experience. The portal
template itself does *NOT* render any output to the frontend itself, it is just being used when instantiating a new
Smint.io Portal from the portal template.

You may wonder why the portal template is a backend component, and not a frontend component. The reason is that the code for
instantiating a new Smint.io Portals portal instance runs in the backend. So, this component type needs to be implemented
using a backend SDK, and not a frontend SDK.

### Resources

A resource is a typed piece of portal content or styling that exists once per portal and is referred to by many components —
a string, a rich text, an image, a video, a menu item, an email, a category, a font or a style. A portal template ships the resources
a portal starts with, and a component configuration points at one instead of duplicating the content.

A resource can additionally be published as an *asset*, so that it appears in searches and is rendered by the ordinary asset components.

### Identity providers

Identity providers implement authentication scenarios for use within Smint.io.

There are default identity provider implementations for OIDC and SAML, but if there is specific authentication workflows required
to authenticate a user, those can be implemented using the *identity provider* component type.

Please note that this component type authenticates *portal end users*. It is not how Smint.io Portals administrators sign in.

## Questions

Please do not hesitate to contact us at [support@smint.io](mailto:support@smint.io) if you run into any issues.

Contributors
============

- Reinhard Holzner, Smint.io GmbH