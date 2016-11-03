                $a = date('Y-m-d 00:00:00',time()-86400);
		$b = date('Y-m-d 23:59:59',time());
		
		$a = strtotime($a);
		$b = strtotime($b);
		
		 [
			'created'=>[
				'$gte'=>new \MongoDate($a),	
				'$lte'=>new \MongoDate($b),
			]	
		] 