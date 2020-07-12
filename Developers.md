This page is meant for **System** and **Module** developers that wish to integrate their systems & modules with **Unidentified Items**, although some information here might be useful for people wanting to write **Macros** as well.

# API

## `ForienIdentification`

This is the only public class exposed by this module. 

### `mystify(itemUuid, options = {replace: false, mystifiedData: undefined})`
* `itemUuid` – `string` – UUID of Original Item to be mystified
* `options` – `Object` – object of options
* `options.replace` – `boolean` – `true` means, Original Item should be replaced with Mystified one
* `options.mystifiedData` – `undefined | Object` – if defined, it acts as a basis for setting data of Mystified Item. Properties not defined will be set to system's default.  

This method handles the Mystification proccess. Fires the `forien-unidentified-items:onMystifyItem` Hook right before mystifying.

### `mystifyReplace(itemUuid)`
* `itemUuid` – `string` – UUID of Original Item to be mystified

Alias for `mystify(itemUuid, {replace: true})`.

### `mystifyAsDialog(itemUuid)`
* `itemUuid` – `string` – UUID of Original Item to be mystified

Opens "Mystify As…" Dialog. Callbacks for buttons fire the `mystify()` method with respective settings. 

### `mystifyAdvancedDialog(itemUuid) `
* `itemUuid` – `string` – UUID of Original Item to be mystified

Opens "Mystify (advanced)…" Dialog. Callbacks for buttons fire the `mystify()` method with respective settings. 

### `identify(item)`
* `itemUuid` – `Item` – instance of Item class to be identified

If item has `OrigData` flag, this method will replace Mystified Item with OrigData.  
Fires the `forien-unidentified-items:onIdentifyItem` hook. If Hook returns `false`, it will not proceed with full identification. 


# Hooks

