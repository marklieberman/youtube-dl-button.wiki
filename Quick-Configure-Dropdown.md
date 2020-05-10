_Note: this is a work-in-progress._

A dropdown menu with a __Quick Configure__ section was added in v1.0.4. This menu is in the top-right of the popup window. You can create a settings profile in this dropdown to quickly re-configure the save location, format, and template.

To create a settings profile, add add an entry to the "Quick Configure" JSON array in the add-on options. The entry has the following format:
```
{
  "name":"Download FHD",
  "saveIn":"T:/Downloads/1080p-Video",
  "format":"bestvideo[width=1920]+bestaudio",
  "template":"1080-%(title)s-%(id)s.%(ext)s"
}
```
Only `name` is required. Any field which is omitted will be set to the default value when the settings profile is loaded.

