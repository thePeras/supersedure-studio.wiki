# Issue and Requirements

Issue [#2856](https://github.com/beekeeper-studio/beekeeper-studio/issues/2856) describes a feature known as **"Streamer Mode"**.

This is a common feature in multiple applications, more in particular, applications that contain sensitive data. This feature aims to hide information for when the user is streaming/screensharing.

The reporter suggested that a toggle icon for enabling/disabling the Streamer Mode would also be an ergonomic way of using this feature.

| Streamer Mode Toggle Button |
| - |
| ![420608304-4ba7d49d-f49a-4863-b267-9217a5f98898](https://github.com/user-attachments/assets/fc93528e-be60-462b-805b-432dfe5e114e)|
| Fig.1 User Print 1 |

The reporter also shared the specific fields that they wanted hidden, namely:

| Host / Port / DB in Saved Connections | The pop-up with the full URL on Hover |
| - | - |
| ![421115860-eb9ab99a-c50e-41d1-8a8b-a24295171219](https://github.com/user-attachments/assets/616b02db-9aab-4475-8c85-0a30f6537d69) | ![421115885-5b5ae907-6f51-4193-a668-c14be7cf7a9c](https://github.com/user-attachments/assets/ca16a418-6c2f-4548-8431-d64e82de7de8) |
| Fig.2 User Print 2 | Fig.3 User Print 3 |

| Host / Port / DB in Connection Settings |  URL when hovering over the DB name after connecting |
| - | - |
| ![421115905-1838c709-ff2c-4a99-bb3a-15c7c1cde6d4](https://github.com/user-attachments/assets/776c48ff-5ba6-497c-9dfb-1e45b696e1d6) | ![421115915-1875bcee-971c-4245-a4b1-6f0a0c23b6af](https://github.com/user-attachments/assets/9b1f458c-9fb0-4633-9012-1feb3ca47622) |
| Fig.4 User Print 4 | Fig.5 User Print 5 |

Expected behavior: When activating Streamer Mode, the above specified fields should become hidden.

This issue probably won't depend on the operating system, but it could be important to specify that I am using Windows 10.


# Source Code Files

The files related to the issue are:

| File | Description |
| ---- | ----------- |
| ConnectionSidebar.vue | A Vue.js component that renders a sidebar interface for managing database connections. |
| ConnectionListItem.vue | A Vue.js component that renders a clickable list item for a database connection, displaying connection details. |
| CommonServerInputs.vue | A Vue.js component that provides a form for configuring database connection details. |
| ConnectionButton.vue | A Vue.js component that displays a connection button in the UI that shows the current database connection details. |

# Design of the Fix

While trying to find a solution for this feature, I just needed to use the selecion tool provided by the 'Inspect'-like feature on the right side of the BeekeeperStudio app. This allowed me to find where were the components that needed to be hidden by the Streamer Mode somewhat quickly.

Note: The Inspect is really useful from a maintenance POV, well done.


The Streamer Mode feature is expected to work like described in the following Sequence Diagram from Figure 6: 

The user clicks the Streamer Mode Icon that is located on the Sidebar, which will update the streamerMode variable to the new value (true/false). Then, the SettingsStore notifies all components and the UI re-renders the affected fields.

| Expected Sequence Diagram |
|-|
| ![LSyn3i8m30NGtQVm1Ne1951N1XW8EO2Lc18fJQBOLSNjSL4PEjh_sPP7KUgwp1aeQEteXJiqQwMG6XL5VpsKZbLJcSGPPe2Dut0nXITyrcdABEYqCyqMt6faiCZ0OSwiRv6KKNQwoRFsXU48_wllLTFhWvGpXZgtMhYexAj_uC53vnBjw9hqZO6Bs7n4kq8mMc8lVW40](https://github.com/user-attachments/assets/f5ab40d7-b9c5-4ee9-8554-9cbba2da0dd3) |
| Fig.6 Streamer Mode Sequence Diagram |

The following State Diagram show sthe binary toggle between modes. The notes in the diagram show an example of what the final result of the Streamer Mode should look like.

| Expected State Diagram |
|-|
| ![RPAnQiCm48PtFSMHKM2oPmY1kf0ERGEXKzhXYi-9m3x1wP8C9MiVe8_O9wdi9aeiHvFuzV_t_H9Q14NHVTl0MeMm9Nds5QqLbKg7My7MREm75CLyO7YjQsD2vyfb-380ARBpnn8LOGQb2_ZPK6LETuCyo3qG1o_dv2EdOCuQrUBeVmiaG7qelFFb6BfpavdlNEioeFhlEvfWsCVk3TKAl](https://github.com/user-attachments/assets/ca7b31a8-40d2-4733-bd3b-d26feb47ac92) |
| Fig.7 Streamer Mode State Diagram |

As I am not 100% familiar with Vue, in the beggining I was trying to propagate the streamerMode variable value from the ConnectionSidebar.vue file to the other components. However, I ended up realizing that using the Store feature from Vue would make it way simpler.

# Update Source Code

## ConnectionSidebar.vue

```jsx
<div class="actions">
    <a @click.prevent="streamerMode = !streamerMode" :title="streamerMode ? 'Disable streamer mode' : 'Enable streamer mode'">
        <i class="material-icons">{{ streamerMode ? 'visibility_off' : 'visibility' }}</i>
    </a>
    <a @click.prevent="refresh"><i class="material-icons">refresh</i></a>
</div>
```

This adds the new button for toggling the Streamer Mode.


```jsx
<connection-list-item
  // ...
  :pinned="true"
  :streamer-mode="streamerMode"
  @edit="edit"
  // ...
/>
```

This sends the value of streamer-mode to the ConnectionListItem.


```jsx
  data: () => ({
    streamerMode : false,
    split: null,
    sortables: {
      labelColor: "Color",
  // ...
  watch: {
    // ...
    async streamerMode(newVal) {
      await this.$settings.set('streamerMode', newVal)
    }
  }
```
This defines the streamerMode variable.


```jsx
     this.$settings.get('connectionsSortBy', 'name'),
      this.$settings.get('connectionsSortOrder', 'asc'),
      this.$settings.get('streamerMode', false).then(mode => {
        this.streamerMode = mode
      })
    ])
```
This sets the streamerMode variable in the $settings.

## ConnectionListItem.vue

```jsx
<div class="subtitle">
  <span
    class="bastion"
    v-if="this.config.sshBastionHost && !streamerMode"
```
This will show the subtitle if sshBastionHost exists and if the Streamer Mode is deactivated.

```jsx
    v-if="this.config.sshHost && !streamerMode"
```
The same as the sshBastionHost but with the sshHost.

```jsx
<span class="connection">
  <span>
    {{ streamerMode ? '******' : subtitleSimple }}
```
If the Streamer Mode is On, the subtitle will only show '******', otherwise it will show the subtitle normally.

```jsx
  title() {
    return this.streamerMode ? 
      'Connection details hidden by Streamer Mode' : 
      this.$bks.buildConnectionString(this.config)
  },
```
When Streamer Mode is On, hovering a Connection will show 'Connection details hidden by Streamer Mode, otherwise it will show the Connection String normally.


## CommonServerInputs.vue

```jsx
  <label for="port">Port</label>
  <input
    :type="streamerMode ? 'text' : 'number'"
    class="form-control"
    name="port"
    :value="streamerMode ? '******' : config.port"
    @input="!streamerMode && (config.port = $event.target.value)"
    :readonly="streamerMode"
  >
```
This hides the Port value as '******' when Streamer Mode is On, otherwise it will show normally.


```jsx
  <label for="Host">Host</label>
  <input
    type="text"
    class="form-control"
    @paste="onPaste"
    name="host"
    :value="streamerMode ? '******' : config.host"
    @input="!streamerMode && (config.host = $event.target.value)"
    :readonly="streamerMode"
  >
```
This hides the Host value as '******' when Streamer Mode is On, otherwise it will show normally.


```jsx
  <label for="user">User</label>
  <input
    type="text"
    name="user"
    :value="streamerMode ? '******' : config.username"
    @input="!streamerMode && (config.username = $event.target.value)"
    class="form-control"
    :readonly="streamerMode"
  >
```
This hides the Username value as '******' when Streamer Mode is On, otherwise it will show normally.

## ConnectionButton.vue

```jsx
  <div
    class="connection-button flex flex-middle"
    v-if="config"
    :title="streamerMode ? 
      'Connection details hidden by Streamer Mode' : 
      $bks.buildConnectionString(config)"
  >
```
This hides the connection details while hovering when Streamer Mode is on.

# Final Result

| Streamer Mode Off | Streamer Mode On |
| - | - |
|![image](https://github.com/user-attachments/assets/0dfbeeba-7bfb-456f-9a03-6489689989e9)|![image](https://github.com/user-attachments/assets/0b15018c-d10d-4217-b3b4-b4fdaec6b619) |
| Fig.8 Button Off | Fig.9 Button On |

| Hidden Host / Port / DB in Saved Connections | The pop-up with the full URL on Hover |
|-|-|
|![image](https://github.com/user-attachments/assets/d6be5cb4-9d4c-4414-a088-48b65fefe9a4) | ![image](https://github.com/user-attachments/assets/ac3af386-c220-4392-b3bf-a582f87c1632)|
| Fig.10 - Hidden Feature 1 | Fig.11 - Hidden Feature 2 |

| Host / Port / DB in Connection Settings |  URL when hovering over the DB name after connecting |
| - | - |
|![image](https://github.com/user-attachments/assets/873c0646-028e-4907-a9e5-33e27cf1b4a2) | ![image](https://github.com/user-attachments/assets/1a458ad3-0270-4b0e-bbd3-9b818b748b6f) |
| Fig.12 - Hidden Feature 3 | Fig.13 - Hidden Feature 4 |

# Pull Request

Proposed fix submitted in the [#2934](https://github.com/beekeeper-studio/beekeeper-studio/pull/2934) PR