   <?php

    /*
    * 由图好快提供。
    */
    class tuhaokuai{
    	static $host = "http://s1.tuhaokuai.com/139.196.222.103";
    	static function image($content,$tag = 'src'){ 
            $preg = "/<\s*img\s+[^>]*?$tag\s*=\s*(\'|\")(.*?)\\1[^>]*?\/?\s*>/i";
            preg_match_all($preg,$content,$out);
            return $out[2];  
        }
        //直接传图片地址
        static function url($url){
        		return self::$host.$url;
        }
        //传一堆字符串，把里面的图片地址换了
        static function str($str){
        		$r = self::image($str);
        		if(!$r){
        			return $r;
        		}
        		foreach($r as $url){
        			$str = str_replace($url, self::$host.$url, $str);
        		}

        		return $str;
        }
        //传入数据图片地址
        static function arr($arr){
        		foreach($arr as $k=>$url){
        			$arr[$k] = self::$host.$url;
        		}
        		return $arr;
        }

    }
    /////////////////////////
