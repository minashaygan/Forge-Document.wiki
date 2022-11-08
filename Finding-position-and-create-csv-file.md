# Finding position


Run the model locally, search your element ID in `Model Browser` and copy the element's name. past it on `/client/pages/DataHelper.js` in line `let room_name = <ELEMENT_NAME>;` then run the model and in developer tools, the center of the element and dbId are shown. With those properties, create a device list on `/server/gateways/synthetic-data`, in JSON format. you can find an example of a file in `devices.json`.

If you know the exact location of the element, run your model and go to `/playground`. Select `Add point` then it creates a device list with a click on `Show point list`. For more information, please read [Autodesk document](https://forge.autodesk.com/en/docs/dataviz/v1/developers_guide/quickstart/replace_model/#optional-use-the-playground-tool-to-position-temporary-sprites)