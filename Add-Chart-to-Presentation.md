For each chart it ads a new slide to presentation with the given chart.

function Charts2Slide(sheet) {
  var slides = SlidesApp.openById('IDHERE');
  var sheet = SpreadsheetApp.openById(PropertiesService.getScriptProperties().getProperty('sheetID')).getActiveSheet();
  
  var charts = sheet.getCharts().length;
  Logger.log('Charts ' + charts);
 
 
    for (var i = 0; i < charts; i++) {
         slides.appendSlide();
         var lastslide = slides.getSlides().length - 1;
         Logger.log('Slides: ' + lastslide);
         var sheetsChart = sheet.getCharts()[i];
         slides.getSlides()[lastslide].insertSheetsChart(sheetsChart);
         Logger.log('Chart ' + i + 'inserted');
         }
 
       Logger.log('Complete');
}