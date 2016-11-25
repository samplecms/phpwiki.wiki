            class tuhaokuai{
        	static $host = "http://s1.tuhaokuai.com/139.196.222.103"
        	static function image($content,$tag = 'src'){ 
                $preg = "/<\s*img\s+[^>]*?$tag\s*=\s*(\'|\")(.*?)\\1[^>]*?\/?\s*>/i";
                preg_match_all($preg,$content,$out);
                return $out[2];  
            }

            static function url($url){
            		return self::$host.$url;
            }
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

        }