You can configure Olog by modifying [configuretion.js](https://github.com/Olog/logbook/blob/master/Olog/public_html/static/js/configuration.js) file.

 * `serviceurl`
 Variable holds URL of the running olog-service. URL must include `resources` folder like in the example. Beware of the port number because service can be ran on http and https addresses at the same time.
 
 * `dateFormat`
 Date format Log's creation and changed date and time are displayed in. These dates are managed by moment.js plugin so format rules are documented at http://momentjs.com/docs/#/displaying/format/.
 
 * `datePickerDateFormat`
 When user selects a date with a datepicker (from - to time filter) date is displayed in a format defined by this variable. Format rules can be found at http://api.jqueryui.com/datepicker/.