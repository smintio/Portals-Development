Guides for the backend MCP tools
================================

These guides are for an agent that works in the Portals administration through the backend MCP tools, and for the person who reviews its work. Each guide covers one area where a call can change more than it seems to, and says what to check first.

| Guide | |
|---|---|
| [Approval workflows reference](approval-workflows.md) | Where each shipped approval workflow is switched on, the type names of `tasks_list`, and the tool for each state and action of a task. |
| [Drafts and live](drafts-and-live.md) | Which changes are saved as a draft for review and which are live at once, and the safe order of work for page edits. |
| [Liquid templates in data processors](liquid-templates.md) | Which data processors take a Liquid template, what each template can read, and how to read any field of an asset with the accessor. |
| [Permissions model](permissions-model.md) | How backend users and frontend users get their permissions, and how to find out why a call was refused. |
| [From a source attribute to a portal search filter](search-pipeline.md) | The two steps that turn an attribute of a source system into a filter in the portal search, and what to check when a filter is missing. |
| [Set up SharePoint and OneDrive](sharepoint-setup.md) | How to set up the SharePoint and OneDrive connectors, standard or high security mode, what the Azure app registration needs, and the order of work from the sign in to the folders. |
| [Shared component configurations](shared-components.md) | Why a change to a component configuration can show on several pages, and how to change one page only. |
| [Texts versus resources](texts-vs-resources.md) | When a text belongs to one component and when it is a resource shared by many pages, and what to do before changing a resource. |

The backend MCP tools also list these guides through `documents_search`, and `document_get` returns their text.

If you are new to administrator-side work, start from [Administrator-side development](../README.md).

## Questions

Please do not hesitate to contact us at [support@smint.io](mailto:support@smint.io) if you run into any issues.
