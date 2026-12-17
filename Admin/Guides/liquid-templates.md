# Liquid templates in data processors

Some data processors take a Liquid template that shapes what they produce: an asset name, a file name, a metadata text or a whole PDF presentation. This guide lists the processors that take one, what each template can read, and how to read any other field of an asset.

## Which processors take a template

| Data processor | Field | The result becomes | The attributes in `metadataAttributes` come from |
|---|---|---|---|
| `asset-override-name` | `LiquidTemplate` | the name of the asset | `OverrideNameAttributes` |
| `asset-download-change-file-name`, mode template | `LiquidTemplate` | the file name of a download, without its extension | `AvailableAttributes` |
| `asset-adjust-metadata`, mode change text with a template | `LiquidTemplate` | the new value of the changed text | `ChangeTextAttributes` |
| `asset-download-generate-presentation` | `LiquidTemplate` | the HTML of a PDF presentation | `AvailableAttributes` |

Read the fields of a processor with `form_schema_get` and kind `data_processor`. A change to a data processor configuration is live at once, there is no draft. To try a new template, create the configuration disabled, attach it to one data source, enable it and check the result, then widen it.

## Names, file names and texts

The first three processors give the template one asset:

| Name | Holds |
|---|---|
| `assetDataObject.metadataAttributes` | the values of the configured attributes, in their order, as texts of the language being rendered. A missing or empty value, and a value without a text in that language, is `nil`, so the positions do not shift |
| `assetDataObject.firstAvailableMetadataAttribute` | the first of them that has a value |
| `assetDataObject.accessor` | every other field of the asset, see below |
| `downloadRenditionId` | the rendition being downloaded, only for `asset-download-change-file-name` |

```liquid
{%- assign code = assetDataObject.metadataAttributes[0] -%}
{%- assign color = assetDataObject.metadataAttributes[1] -%}
{%- if color != blank -%}{{ code }} - {{ color }}{%- else -%}{{ code }}{%- endif -%}
```

How the result is used:

- The template is rendered **once per language** that the attribute values have, and each result becomes the text of that language. When the result for the default language is empty, nothing changes, so an asset without the attributes keeps its name.
- For a name or a file name only the **first line that is not empty** counts. Line breaks around Liquid tags do not matter, but text on a second line is lost. Use `{%-` and `-%}` to keep the output on one line.
- The default template `{{ assetDataObject.firstAvailableMetadataAttribute }}` is not rendered at all, the first value is taken directly.

## Presentations

`asset-download-generate-presentation` gives the template the whole download:

| Name | Holds |
|---|---|
| `texts` | the configured texts `Text1` to `Text10`, as many as `NumberOfTexts` says, in the request language |
| `richTexts` | the configured rich texts, as HTML |
| `assetDataObjectGroups` | the assets, in groups of `AssetsPerPage`, one group for each page |
| `assetDataObjectGroups[].assetDataObjects[].base64EncodedImage` | the image, for `src='data:image/jpeg;base64, …'` |
| `assetDataObjectGroups[].assetDataObjects[].metadataAttributes` | the values of `AvailableAttributes`, as texts in the request language |
| `assetDataObjectGroups[].assetDataObjects[].accessor` | every other field of the asset, see below |

```liquid
{% for assetDataObjectGroup in assetDataObjectGroups %}
  <div class='page'>
    {% for assetDataObject in assetDataObjectGroup.assetDataObjects %}
      <div class='tile'>
        <img src='data:image/jpeg;base64, {{ assetDataObject.base64EncodedImage }}' />
        <div class='name'>{{ assetDataObject.metadataAttributes[0] }}</div>
        {% if assetDataObject.metadataAttributes[1] %}
          <div>{{ texts[1] }}: {{ assetDataObject.metadataAttributes[1] }}</div>
        {% endif %}
      </div>
    {% endfor %}
  </div>
{% endfor %}
```

Give each page a fixed size and a page break, for example `width: 1920px; height: 1080px; page-break-before: always;`. A font is loaded with a `link` to its CSS, and a logo can be an inline SVG `img`.

**Empty texts are left out of `texts`.** When `Text2` is empty, `texts[1]` holds `Text3`. Fill every text up to `NumberOfTexts`, or the labels move to the wrong rows.

## Reading any field with the accessor

`accessor` reads fields that are not in the attribute list. It has the same getters as the data object accessor of a Dynamic Content Routing script, described in the [script reference](../DynamicContentRouting/docs/smintio-dcr-script-reference.md#user-content-the-data-object-accessor). In a template they are called as functions, with the path as separate arguments:

```liquid
{%- assign accessor = assetDataObject.accessor -%}
{%- assign collections = accessor.getStringArrayValueByPath("rawData", "c1___Asset", "collection", "collection_tags", "smintIoListDisplayName") -%}
{%- assign skus = accessor.getStringArrayValueByPath("rawData", "c1___Asset", "assetProducts", "aliases", "value") -%}
{{ collections | sort_natural | join: " " }} - {{ skus | first }}
```

- A path starts with `rawData` and the entity key of the connector, then the property keys. Find them with `metamodel_get`, as the `json_path_selector` of an attribute lists them separated by dots.
- A path through a list, such as `assetProducts` or the values of a taxonomy field, collects the values of every element for the `…ArrayValueByPath` getters, and takes the first value found for the other getters.
- End the path of a taxonomy field with `smintIoListDisplayName` for its names in the request language, or with `smintIoId` for its keys. Compare on keys, show names.
- A getter that finds nothing returns `nil`, also the array getters. Test with `== blank`.
- `getDataObjectValue…` and `getDataObjectArrayValue…` are not available in a template.

```liquid
{%- assign types = accessor.getStringArrayValueByPath("rawData", "c1___Asset", "type", "type_tags", "smintIoId") -%}
{%- if types contains "a1b2c3" -%}Render{%- endif -%}
```

## Limits

- A template stops after 8,192 steps. A loop over many assets that runs another loop over many fields can reach that.
- A template with a syntax error, or one that runs out of steps, is an error in the data processor, not an empty result. The calls of the data sources it is attached to can fail with it, so check a new template on one data source before you widen it.
- Dates and numbers are formatted in the request language, `{{ "now" | date: "%d.%m.%Y" }}` gives a fixed format.

## Things that are easy to get wrong

- **Text on a second line of a name or file name template.** Only the first line counts.
- **An empty text in a presentation.** Every later label moves one place, see above.
- **Comparing display names.** They change with the language and when someone renames a value in the source system. Compare keys.
- **Testing an empty array.** The accessor returns `nil`, not an empty array. Use `== blank`.
- **A template that is saved live.** Every data source the configuration is attached to uses the new template at once, and a broken template breaks the calls of all of them.
