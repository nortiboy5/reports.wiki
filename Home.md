        <html>
        <head>

        <link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.10.16/css/jquery.dataTables.min.css"/>
        <link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/rowgroup/1.0.2/css/rowGroup.dataTables.min.css"/>
        <script type="text/javascript" src="http://code.jquery.com/jquery-1.12.4.js"></script>
        <script type="text/javascript" src="https://cdn.datatables.net/v/dt/dt-1.10.16/datatables.min.js"></script>
        <script type="text/javascript" src="https://cdn.datatables.net/rowgroup/1.0.2/js/dataTables.rowGroup.min.js"></script>
        <script>
        var sourceData = [
        			[ "facebook.com", "-", "video", "test", "/ver1", "12,902", "1,090", "503", "453", "40%", "10", "35", "3" ],
        			[ "facebook.com", "-", "video", "people_inst", "-", "0", "0", "495", "453", "45%", "10", "35", "3" ],			
        			[ "direct", "pohjhj", "-", "-", "/ver2", "1,402", "90", "53", "31", "55%", "2", "12", "1" ],						
                  ];
        function GroupBy(col_index)
        {
           $('#example').DataTable( {
        	   "iDisplayLength": 50,
        		data: sourceData,     
        		columns: [
        			{ title: "Referral" },
        			{ title: "Code" },			
        			{ title: "Campaign" },
        			{ title: "Media" },			
        			{ title: "Landing" },
        			{ title: "Views" },
        			{ title: "Clicks" },
        			{ title: "Installs" },
        			{ title: "SignUps" },
        			{ title: "Alives" },
        			{ title: "Trials" },
        			{ title: "Paids" },
        			{ title: "Breaks" },
                  ],
            	"columnDefs": [
                    { "visible": false, "targets": col_index }
                ],
            	fixedHeader: true,
            	order: [[col_index, 'asc']],
               rowGroup: {
                    endRender: null,
                    startRender: function ( rows, group ) {
                    
                    	var viewsSum = rows
                            .data()
                            .pluck(5)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        viewsSum = $.fn.dataTable.render.number(',', '.', 0, '').display( viewsSum );

                    	var clicksSum = rows
                            .data()
                            .pluck(6)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        clicksSum = $.fn.dataTable.render.number(',', '.', 0, '').display( clicksSum );
                        
                        var installsSum = rows
                            .data()
                            .pluck(7)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        installsSum = $.fn.dataTable.render.number(',', '.', 0, '').display( installsSum );

                        var singupsSum = rows
                            .data()
                            .pluck(8)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        singupsSum = $.fn.dataTable.render.number(',', '.', 0, '').display( singupsSum );

                        var aliviesAvg = rows
                            .data()
                            .pluck(9)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0) / rows.count();
                        aliviesAvg = $.fn.dataTable.render.number(',', '.', 0, '').display( aliviesAvg );
                             	
                        var trialsSum = rows
                            .data()
                            .pluck(10)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        trialsSum = $.fn.dataTable.render.number(',', '.', 0, '').display( trialsSum );
                        
                        var paidsSum = rows
                            .data()
                            .pluck(11)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        paidsSum = $.fn.dataTable.render.number(',', '.', 0, '').display( paidsSum );

                        var breaksSum = rows
                            .data()
                            .pluck(12)
                            .reduce( function (a, b) {
                                return a + b.replace(/[^\d]/g, '')*1;
                            }, 0);
                        breaksSum = $.fn.dataTable.render.number(',', '.', 0, '').display( breaksSum );

                        return $('<tr/>')
                            .append( '<td colspan="4">'+group+'</td>' )
                            .append( '<td>'+viewsSum+'</td>' )
                            .append( '<td>'+clicksSum+'</td>' )                    
                            .append( '<td>'+installsSum+'</td>' ) 
                            .append( '<td>'+singupsSum+'</td>' ) 
                            .append( '<td>'+aliviesAvg+'%</td>' )
                            .append( '<td>'+trialsSum+'</td>' )
                            .append( '<td>'+paidsSum+'</td>' )
                            .append( '<td>'+breaksSum+'</td>' )
                    },
                    dataSrc: col_index
                }
            } );
        }          
        $(document).ready(function() {
        GroupBy(0);
        } );

        </script>
        <style>
        body{font-family:Tahoma;font-weight: normal;font-size:14px};
        table.dataTable tr.group-end td {
            text-align: right;
            font-weight: normal;
        }
        table.dataTable td, table.dataTable th {font-size:12px}
        table {text-align:center;}
        table th:first-child, td:first-child {text-align:left;}
        table td {padding:4 !important};
        </style>
        </head>
        <body>
        <a href="#" onclick="$('#example').DataTable().destroy();GroupBy(0);">Group by Referral</a><br/>
        <a href="#" onclick="$('#example').DataTable().destroy();GroupBy(1);">Group by RefCode</a><br/>
        <a href="#" onclick="$('#example').DataTable().destroy();GroupBy(2);">Group by Campaign</a><br/><br/>
        <table id="example" class="display" cellspacing="0" width="100%">
        </table>
        </body>
        <html>