# Approval workflows reference

How the shipped approval workflows reach the task list, which type name each one has in `tasks_list`, and which tool moves a task to its next state.

For how a component developer writes a task handler, read guide:task-handlers instead.

## Where a workflow is switched on

A portal visitor starts a workflow from a page. Two settings decide it. A permission of the frontend user group decides when a visitor must ask, and a field of the form component on the request page decides which handler takes the request.

| Workflow | When a visitor must ask | Form field that picks the handler | Default handler |
|---|---|---|---|
| Request access to a page | `page_permissions_set` gives the group the type `request_access` on the page, with `request_access_page_configuration_uuid` | `requestRequestAccessTaskHandlerId` of the request access form | `approval_process_request_access_task` |
| Request access to the portal | `frontend_user_group_scenario_permissions_set` sets `request_access_scenario` to `request_access_available` for the anonymous users group. It works only when the page scenario is not `advanced` | `requestRequestAccessTaskHandlerId` of the request access form | `approval_process_request_access_task` |
| Request permission for a data source | `frontend_user_group_data_adapter_permissions_set` gives the group the type `request_permission`, with `request_permission_page_configuration_uuid` | `requestRequestPermissionTaskHandlerId` of the request permission form | `approval_process_request_permission_task` |
| Request a download | `frontend_user_group_scenario_permissions_set` sets `downloads_scenario` to `hi_res_downloads_request_allowed`. The first page of type request download takes the request | `requestRequestDownloadTaskHandlerId` of the request download form | `simple_form_request_download_task` |
| Upload review | Every upload through the Asset upload form creates a task | `uploadAssetsTaskHandlerId` of the Asset upload form | `simple_form_upload_assets_task` |
| Edit asset metadata | Every change through the Edit asset metadata form creates a task | `editAssetMetadataTaskHandlerId` of the Edit asset metadata form | `simple_form_edit_asset_metadata_task` |
| Generic request | Every request through the generic request form creates a task | `requestRequestGenericTaskHandlerId` of the generic request form | `request_generic_task` |

The value of a form field is the handler key with the prefix `th-smintio-tasks-`, for example `th-smintio-tasks-review_process_upload_assets_task`. Read the values a field takes with `form_allowed_values_search`, never build one by hand.

A `simple_form_` handler completes the task as soon as the visitor sends it, and an `approval_process_` or `review_process_` handler waits for an administrator. The request download, Asset upload and Edit asset metadata forms start on the `simple_form_` handler, so no task waits for an administrator until the field is changed. Requests for access and for permission have no `simple_form_` handler, so an administrator always decides them.

The admin UI labels the handlers by name, for example "Approve download request (manual approval process)" and "Approve download request (automatic grant)", or "Asset upload (manual review process)" and "Asset upload (immediate completion)".

The admin UI steps for each row are in the document Approval workflows from `documents_search`.

## Type names

`tasks_list` returns the key of the handler in the `type` field of each row, not the task type of the handler. Filter with the key, through `filterByTaskType`.

| Task type | `tasks_list` type | Process |
|---|---|---|
| `task-type-request-access` | `approval_process_request_access_task` | manual |
| `task-type-request-permission` | `approval_process_request_permission_task` | manual |
| `task-type-request-download` | `approval_process_request_download_task` | manual |
| `task-type-request-download` | `simple_form_request_download_task` | automatic |
| `task-type-upload-assets` | `review_process_upload_assets_task` | manual |
| `task-type-upload-assets` | `simple_form_upload_assets_task` | automatic |
| `task-type-edit-asset-metadata` | `review_process_edit_asset_metadata_task` | manual |
| `task-type-edit-asset-metadata` | `simple_form_edit_asset_metadata_task` | automatic |
| `task-type-request-generic` | `request_generic_task` | manual |
| `task-type-generic` | `it_admin_setup_task` | manual |

A task of a handler that a customer component adds has a key of its own, so expect type names outside this table.

## States and actions

An action is offered only in the states the table names. `task_get` returns the actions a task offers now, so read it before you act.

| `tasks_list` type | State | Actions | Next state |
|---|---|---|---|
| `approval_process_request_access_task` | `new` | `approve`, `decline`, `ignore` | `done`, `declined`, `ignored` |
| `approval_process_request_permission_task` | `new` | `done`, `decline`, `ignore` | `done`, `declined`, `ignored` |
| `approval_process_request_download_task` | `new` | `approve`, `decline`, `ignore` | `approved`, `declined`, `ignored` |
| `review_process_upload_assets_task` | `new` | `create_assets`, `decline`, `ignore` | `assets_created`, `declined`, `ignored` |
| `review_process_upload_assets_task` | `assets_created` | `done` | `done` |
| `review_process_edit_asset_metadata_task` | `new` | `approve`, `decline`, `ignore` | `metadata_updated`, `declined`, `ignored` |
| `review_process_edit_asset_metadata_task` | `metadata_updated` | `done` | `done` |
| `request_generic_task`, `it_admin_setup_task` | `new` | `done`, `ignore` | `done`, `ignored` |

`assets_created` and `metadata_updated` are not final, so `tasks_list` with `excludeDone` true still lists such a task. Close it with `done`.

A `simple_form_` task offers `done` in `new`, and the form runs it when the visitor sends it, so such a task is normally closed already.

`decline` tells the visitor by email. `ignore` closes the task without an email.

## Tools

| Step | Tool |
|---|---|
| Find open tasks | `tasks_list` with `excludeDone` true. Pass `xPortalUuid` when the permission to read tasks comes from a portal |
| Read one task and its actions | `task_get` |
| Approve a request for access | `access_request_approve`, which adds the requester to frontend user groups first, as the admin UI does |
| Approve a request for access without a group | `task_action_perform` with `approve` |
| Every other action | `task_action_perform` with an action that `task_get` lists |
| Follow the action | `background_task_get` with the background task of the answer |
| Review all open requests for access | the prompt `review_access_requests` |

`task_action_perform` and `access_request_approve` can send an email to the visitor. Name the task, the action and the requester, and wait for a clear yes before you call them. `doNotSendEmailNotification` holds back the done or declined email of a request for access or permission.

Always pass the `version` of the task, read with `task_get` right before the action. Without it no stale check runs. `access_request_approve` refuses a closed task or a stale version before it invites anybody.

## Read more

- The document Approval workflows from `documents_search`, for the admin UI steps.
- guide:custom-forms, for a request form with fields of its own.
- guide:permissions-model, when a task call is refused.
