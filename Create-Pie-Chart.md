function myFunction() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getSheetByName('SHEETNAMEHERE');
 
 
  var chart = sheet.newChart().asPieChart();
 
     chart.setPosition(1, 1, 0, 0);
     chart.addRange(sheet.getRange(3,10,13,1));
     chart.addRange(sheet.getRange(3,12,13,1));
     
             chart.setOption( 'slices',{ 
                                         1:{color:'#0E202C',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         2:{color:'#19334A',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         3:{color:'#224764',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         4:{color:'#2B5B81',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         5:{color:'#3775A6',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         6:{color:'#3F82B7',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         7:{color:'#5B96C2',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         8:{color:'#77A9CE',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         9:{color:'#95B9D9',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         10:{color:'#B2CCE3',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}}
                                         });
                                         
             chart.setOption( 'pieSliceText',{ 
                                         color:'#FFFFFF',
                                         });   
                                         
             chart.setTitle('Site1');
             
     sheet.insertChart(chart.build());      


   var chart = sheet.newChart().asPieChart();
 
     chart.setPosition(20, 2, 0, 0);
     chart.addRange(sheet.getRange(3,20,13,1));
     chart.addRange(sheet.getRange(3,22,13,1));
     
             chart.setOption( 'slices',{ 
                                         1:{color:'#553E1E',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         2:{color:'#765528',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         3:{color:'#976D33',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         4:{color:'#B78540',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         5:{color:'#D99C4B',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         6:{color:'#DDAB64',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         7:{color:'#E3BB80',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         8:{color:'#E9C89B',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         9:{color:'#EFD8B6',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}},
                                         10:{color:'#F6E7D2',pieSliceText:'label',pieSliceTextStyle:{color:'#FFFFFF'}}
                                         });
                                         
             chart.setOption( 'pieSliceText',{ 
                                         color:'#FFFFFF',
                                         });  
                                         
              chart.setTitle('Title');
     sheet.insertChart(chart.build());      

}