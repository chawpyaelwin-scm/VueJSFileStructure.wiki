In alte-meister-front,      
   
 * to prevent the text typing and to set type number and Japan Font only => we use event.keycode

     ```
         isNumber: function(e, filterCondition) {
         if (e.keyCode < 48 || e.keyCode > 57) {
          e.preventDefault();
         } else {
         return true;
         }
         this.search(filterCondition);
         }



 * to prevent the google auto translate, setted **value ="notranslate"** in index.html file

  ```<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=0">
    <meta name="google" value="notranslate">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <link rel="manifest" href="./manifest.json">
    <title>戒名クラウド - 注文システム</title>
  </head>
  <body>
    <noscript>
      <strong>We're sorry but hoshi-front doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
  </html>
```


* to print the page,

     we use **window.print** and for print page design we use media print 
    
    ```@media print {
  * {
    -webkit-print-color-adjust: exact !important; /*Chrome, Safari */
    color-adjust: exact !important; /*Firefox*/
  }
  @page {
    size: portrait;
    margin-top: 20mm;
    margin-bottom: 20mm;
    margin-left: -40mm;
    margin-right: 0;
  }
  @page :first {
    size: portrait;
    margin-top: 8mm;
    margin-bottom: 20mm;
    margin-left: -40mm;
    margin-right: 0;
  }}
   