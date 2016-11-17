    namespace modules\home;
use db;
class welcome{ 
	
	 public function index(){
	 	for($i=1;$i<16;$i++){
	 		if($i<10){
	 			$i = "0".$i;
	 		}
	 		$a = "http://www.pharmaco.sdu.edu.cn/shifan/8/swf/".$i.".swf";
	 		$name = $i.".swf";
	 		$f = WEB.'/swf/'.$name;
	 		if(!file_exists($f))
	 			file_put_contents($f,file_get_contents($a));
	 		echo $a."<br>";
	 	}
	 	
	 	exit;
	 	echo "<img src='/home/welcome/qr' />";
	 	
	 	
	 	
	 	
	 	
	 	$data = db::pager(['table'=>'a','size'=>2]);
	 	 
	  	if(is_post()){
	  		echo "validate:".\token::check($_POST['_token']);
	  		exit;

	  	} 
	  	return view('index',$data);
	 }
  	
	 
	 function md5(){
	 	echo md5(file_get_contents(WEB.'/'.$_GET['f']));
	 }
	 
	 function qr(){
	 	
	 	$logo = WEB.'/qr_logo.png.jpg';//准备好的logo图片
	 	$QR = WEB.'/qr.png';//已经生成的原始二维码图
	 	 
	 	
 		$QR = imagecreatefromstring(file_get_contents($QR));
 		$logo = imagecreatefromstring(file_get_contents($logo));
 		$QR_width = imagesx($QR);//二维码图片宽度
 		$QR_height = imagesy($QR);//二维码图片高度
 		$logo_width = imagesx($logo);//logo图片宽度
 		$logo_height = imagesy($logo);//logo图片高度
 		$logo_qr_width = $QR_width / 5;
 		$scale = $logo_width/$logo_qr_width;
 		$logo_qr_height = $logo_height/$scale;
 		$from_width = ($QR_width - $logo_qr_width) / 2;
 		//重新组合图片并调整大小
 		
 		imagecopyresampled($QR, $logo, $from_width, $from_width, 0, 0, $logo_qr_width,
 				$logo_qr_height, $logo_width, $logo_height);
 		
	 	//输出图片
	 	header('Content-Type: image/png');

		imagepng($QR);
		imagedestroy($QR);
			 	
	 	
	 }
}