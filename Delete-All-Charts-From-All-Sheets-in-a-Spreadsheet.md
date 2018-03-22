function RemoveAllCharts() {

var ss = SpreadsheetApp.getActive();
var sheet = ss.getSheets()

for (var x in sheet) {
                      var sheet = ss.getSheets()[x].activate();
                      var charts = sheet.getCharts();

                      for (var i in charts) {
                                             sheet.removeChart(charts[i]);
                                            }
                      }
  
}
