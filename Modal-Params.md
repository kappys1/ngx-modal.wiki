In Params, you can add all params that you need for init your component, but for modal, you can pass this params:

* **enableBackdropDismiss** : if you want close modal when the user click in backdrop.
* **class** : if you want set a className into ngx-modal tag.

## Example:
```
const params = { class: ['fade'], enableBackdropDismiss: true}
this.modalService.create(SampleModalComponent, params).then((modal: NgxModal) => {
  modal.open();
  modal.onDestroy.subscribe(val => { window.alert('Modal Destroyed'); });
});
```

**if you want animate the modal with 'fade', you should to create this style in your stylesheet.**
