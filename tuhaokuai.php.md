   <?php

    /*
    * 由图好快提供。
    */
    class tuhaokuai{
    	static $host = "http://s1.tuhaokuai.com/www.img.com";
    	static function image($content,$tag = 'src'){ 
            $preg = "/<\s*img\s+[^>]*?$tag\s*=\s*(\'|\")(.*?)\\1[^>]*?\/?\s*>/i";
            preg_match_all($preg,$content,$out);
            return $out[2];  
        }
        //直接传图片地址
        static function url($url,$par = null){
        		$url = self::set($url,$par);
        		return self::$host.$url;
        }
        //传一堆字符串，把里面的图片地址换了
        static function str($str,$par = null){
        		$r = self::image($str);
        		if(!$r){
        			return $r;
        		}
        		foreach($r as $url){
        			$url = self::set($url,$par);
        			$str = str_replace($url, self::$host.$url, $str);
        		}

        		return $str;
        }
        //传入数据图片地址
        static function arr($arr,$par = null){
        		foreach($arr as $k=>$url){
        			$url = self::set($url,$par);
        			$arr[$k] = self::$host.$url;
        		}
        		return $arr;
        }

        static function set($url,$par = null){
        		if($par){
        			$w = $par['w']?:0;
        			$h = $par['h']?:0;
        			$cache = "/cache!".$w."x".$h;
        			$url  = $cache.$url;
        		}
        		return $url;
        } 
    }
    /////////////////////////
