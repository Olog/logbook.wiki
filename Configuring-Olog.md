You can configure Olog by modifying [configuretion.js](https://github.com/Olog/logbook/blob/master/Olog/public_html/static/js/configuration.js) file.

 * `serviceurl`
 Variable holds URL of the running olog-service. URL must include `resources` folder like in the example. Beware of the port number because service can be ran on http and https addresses at the same time.
 
 * `dateFormat`
 Date format Log's creation and changed date and time are displayed in. These dates are managed by moment.js plugin so format rules are documented at http://momentjs.com/docs/#/displaying/format/.
 
 * `datePickerDateFormat`
 When user selects a date with a datepicker (from - to time filter) date is displayed in a format defined by this variable. Format rules can be found at http://api.jqueryui.com/datepicker/.

 * `datePickerTimeFormat`
 In jQuery datepicker user cannot set time, so datetimepicker plugin must be added and configured. Time format rules can be found at http://trentrichardson.com/examples/timepicker/.
 
 * `datePickerDateFormatMometParseString`
 After date and time are set by datetimepicker, they have to be parsed by Javascript. For parsing date and time we again user moment.js and so we must define another variable that holds the format for parsing value. Rules for parsing can be again found at http://momentjs.com/docs/#/parsing/
 
 * `datePickerFirstName`
 Define day that start a week in datetimepicker. Available values are
  * 0 - Sunday,
  * 1 - Monday,
  * 2 - Tuesday,
  * 3 - Wednesday,
  * 4 - Thursday,
  * 5 - Friday,
  * 6 - Saturday.