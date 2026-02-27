Tag helper for render Bootstrap modals

```html
<bs-modal id="modal-id" title="Title Text">
    <bs-modal-body>
        Modal body content
    </bs-modal-body>
    <bs-modal-footer>
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
    </bs-modal-footer>
</bs-modal>
```

| Name                | Required | Data Type       | Default Value | Description |
| ------------------- | -------- | --------------- | ------------- | ----------- |
| id                  | Optional | string          | NULL          | Sets the id of the modal. Technically optional but the id is normally used to target modals to open them |
| title               | Optional | string          | NULL          | Sets the title of the modal. Does nothing if show-header is set false |
| show-header         | Optional | boolean         | True          | Sets if the modal-header element should be rendered this include the close button in the top right |
| dialog-scrollable   | Optional | boolean         | False         | Sets if the modal-dialog scrolls vertically. [Bootstrap Docs](https://getbootstrap.com/docs/5.3/components/modal/#scrolling-long-content) |
| vertically-centered | Optional | boolean         | False         | Set the modal to open in the middle of the viewport. [Bootstrap Docs](https://getbootstrap.com/docs/5.3/components/modal/#vertically-centered) |
| static-backdrop     | Optional | Boolean         | False         | If true, the modal cannot be closed by clicking the backdrop or hitting ESC. [Bootstrap Docs](https://getbootstrap.com/docs/5.3/components/modal/#static-backdrop) |
| modal-width         | Optional | ModalWidth      | NULL          | Sets the width of the modal. Uses `TowerSoft.TagHelpers.Options.ModalWidth` enum. [Bootstrap Docs](https://getbootstrap.com/docs/5.3/components/modal/#optional-sizes) |
| modal-fullscreen    | Optional | ModalFullscreen | NULL          | Sets the fullscreen settings of the modal. Uses `TowerSoft.TagHelpers.Options.ModalFullscreen` enum. [Bootstrap Docs](https://getbootstrap.com/docs/5.3/components/modal/#fullscreen-modal) |