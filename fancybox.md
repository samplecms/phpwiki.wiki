<code>
<script src="http://cdn.bootcss.com/jquery-infinitescroll/2.0b2.120520/jquery.infinitescroll.js"></script>
$('#content').infinitescroll({
					    navSelector  : "div.navigation",            
					    nextSelector : "div.navigation a:last",    
					    itemSelector : "#content div.post",
					    loading      :
						    {
								msgText  : "内容加载中,请稍等",
					    		finishedMsg     : '内容全部加载好了，没有更多内容了！'
						    }
					    
				});
	
<div id='content' class="upsec">
	<div class='post'> 
		
		<a class="fancybox" rel="group" href="images/t01.jpg"  >
			 	<img   src="images/t01.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 	
		<a class="fancybox" rel="group" href="images/t02.jpg"  >
			 	<img  src="images/t02.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 
		<a class="fancybox" rel="group" href="images/t03.jpg"  >
			 	<img   src="images/t03.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 	
		<a class="fancybox" rel="group" href="images/t04.jpg"  >
			 	<img  src="images/t04.jpg" alt=""/>
		</a>
			 	
	</div>
	
	<div class='post'> 
		
		<a class="fancybox" rel="group" href="images/t01.jpg"  >
			 	<img   src="images/t01.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 	
		<a class="fancybox" rel="group" href="images/t02.jpg"  >
			 	<img   src="images/t02.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 
		<a class="fancybox" rel="group" href="images/t03.jpg"  >
			 	<img   src="images/t03.jpg" alt=""/>
		</a>
	</div>
	<div class='post'> 	
		<a class="fancybox" rel="group" href="images/t04.jpg"  >
			 	<img   src="images/t04.jpg" alt=""/>
		</a>
			 	
	</div>	 	
			 
</div>

<div class='navigation' style="clear:both;display:none;" >
	<a href="next.php?page=1" style="color:red;">1</a>
</div>


</code>