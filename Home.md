+ <? php
+ // Votre RadioUID
+ $ Radiouid = "f17bbc4d-df4a-4ff9-baf3-9de8fc6a7b46";
+ // Votre apikey
+ $ Apikey = "d3a12610-5d06-4f47-a474-f7e630748ac7";
+ // Inclusief Cover Art?
+ $ Dekking = "yes"; // "Ja of nee"
+ // Aantal resultaten te verkrijgen
+ $ Bedrag = "50";
+ // Type Resultaat DAT u zult ontvangen
+ $ Type = "xml"; // 'Xml "of" string "
+
+ / * --------------------------------- * /
+ / * ####! Niet te Veranderen! ! #### * /
+ / * --------------------------------- * /
+ $ Cache = './cache_api.txt';
+
+ $ Vervallen = time () - 310;
+ If (file_exists ($ cache) && filemtime ($ cache)> $ Vervallen) {echo file_get_contents ($ cache);}
+ Anders {
+ $ Context = stream_context_create (array ( 'http' => array ( 'time-out' => 30)));
+ Raak ($ ​​cache);
'. Http://api.radionomy.com/tracklist.cfm?radiouid='.$radiouid' + $ Xml = file_get_contents ( '(isset ($ apikey) & apikey =' $ apikey:.?. ''). (isset ($ bedrag) & amount = '$ bedrag:?.' ') (isset ($ cover) "& dekking =' $ omslag :. ''. (isset ($ type)?)" & type = '. ?. Soort $: ''), 0, $ context);
+ If ($ xml)
+ File_put_contents ($ cache, $ xml);
+ Echo file_get_contents ($ cache);
+}
+?>