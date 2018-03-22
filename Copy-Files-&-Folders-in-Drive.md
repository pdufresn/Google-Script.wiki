function CopyTemplates() {

    var sheet = SpreadsheetApp.getActiveSpreadsheet();  
    var Title = PropertiesService.getScriptProperties().getProperty('title');
    var destFolder = DriveApp.getFolderById("FOLDERIDHERE"); 

    var newFolder = DriveApp.getFolderById(destFolder.getId()).createFolder(Title);
    var newestFolder = DriveApp.getFolderById(newFolder.getId());
    var TemplateSlide = ('1WTVAybIrdRy2VyMWHMSaWOTlttxykZK5DkMBZJsUAcg');
          
    var sheetID = DriveApp.getFileById(sheet.getId()).makeCopy(Title, newestFolder).getId();
    var SlideID = DriveApp.getFileById(TemplateSlide).makeCopy(Title, newestFolder).getId();
    var url = SpreadsheetApp.openById('SPREADSHEETIDHERE').getSheetByName("Data").getRange(18,2).getValue();
    Logger.log(url);
    
PropertiesService.getScriptProperties().setProperty('sheetID',sheetID);
PropertiesService.getScriptProperties().setProperty('SlideID',SlideID);
PropertiesService.getScriptProperties().setProperty('url',url);
Logger.log(PropertiesService.getScriptProperties().getProperty('url'));

//PropertiesService.getScriptProperties().setProperty('sheetID','SHEETIDHERE');
//PropertiesService.getScriptProperties().setProperty('SlideID','SLIDEIDHERE');

var sheetID = PropertiesService.getScriptProperties().getProperty('sheetID');
var SlideID = PropertiesService.getScriptProperties().getProperty('SlideID');
Logger.log(sheetID)

var FolderUrl = DriveApp.getFolderById(newestFolder.getId()).getUrl();

PropertiesService.getScriptProperties().setProperty('FolderUrl',FolderUrl);

SpreadsheetApp.openById(sheetID).getSheetByName("Data").getRange(18,2).setValue(PropertiesService.getScriptProperties().getProperty('url'));

SpreadsheetApp.openById(sheetID).getSheetByName("Data").getRange(5,2).setValue(PropertiesService.getScriptProperties().getProperty('SlideID'));

  }

  
 

