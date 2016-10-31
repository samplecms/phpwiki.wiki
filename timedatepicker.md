
                 $( ".date" ).datetimepicker({
	            	onSelect: function(dateText, inst) {
	            		var arr = dateText.split(" ");
	            		var day = new Date(Date.parse(arr[0]));
	            		var today = new Array('周日','周一','周二','周三','周四','周五','周六');  
	            		var week = today[day.getDay()];
	            		$('.date').val(arr[0]+"    "+week+"    "+arr[1]);
	            		 
	            	},
	            	onClose : function(dateText, inst) {
	            		$('.date').val(dateText);
	            	},
	            	controlType: 'select',
	            	oneLine: true,
	            	timeFormat: 'H:mm',
	            	currentText:'现在',
	            	closeText:'完成',
	            	timeText:'时间',
	            	timeOnlyTitle:'选择时间'
	            });/*日历*/
