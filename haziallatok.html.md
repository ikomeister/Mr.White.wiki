///*<!DOCTYPE HTML>
//<html>
//<head>
//<meta charset="utf-8">
//<title>Haziallatok</title>
//<link rel="stylesheet" href="css/style.css"/>
//</head>
//<body>
  // <audio id="tehen" src="Allathangok/tehen.wav"></audio>
 //  <audio id="lo" src="Allathangok/lo.wav"></audio>
 //  <audio id="malac" src="Allathangok/malac.wav"></audio>
 //  <audio id="liba" src="Allathangok/liba.wav"></audio>
 //  <audio id="csirke" src="Allathangok/csirke.wav"></audio>
  // <audio id="birka" src="Allathangok/birka.wav"></audio>
 //  <div id="nav"><br>
      <div id="nav_wrapper">
	  <ul>
	  <li><a href="haziallatok.html">Kezdőlap</a></li>
	  <li><a href="keszitok.html">Készitők</a></li>
	  <li><a href="hasznalati.html">Használati utasítás</a></li>
	  </ul>
      </div>
   </div>
   <div>
   	<header>Falusi állatok</header>
   </div>
   <div id="gallery">
       <ul>
         <li><img  src="tehen.jpg" width="250" height="250" title="tehen" onmouseover="play(this)" onmouseleave="stop()" ></a><span>A szarvasmarha (Bos primigenius vagy Bos taurus) párosujjú patás állat, kérődző. Háziasított alakja a házi szarvasmarha vagy házimarha, amely a ma már kihtitle őstuloktól (Bos primigenius primigenius és Bos primigenius namadicus) származik. A házi szarvasmarhák genetikai állományuk alapján két alfajba sorolhatók, az Ázsia nagy területén elterjedt úgynevezett „brahman” típusnak vagy zebunak vállpúpja van (Bos primigenius indicus), míg a világ többi részén a púp nélküli közönséges szarvasmarha (Bos primigenius taurus) a megszokott. A házi szarvasmarhát korábban az őstuloktól eltérő külön fajnak tartották (Bos taurus).</span></li>
         <li><img src="lo.jpg" width="250" height="250" title="lo" onmouseover="play(this)" onmouseleave="stop()"><span>A ló (Equus caballus) az emlősök (Mammalia) osztályának a páratlanujjú patások (Perissodactyla) rendjébe, ezen belül a lófélék(Equidae) családjába tartozó faj. Ma már csak háziasított vagy háziasítottból visszavadult formáiban ismert. Legközelebbi rokona a vadló (Equus ferus). Egyes nézetek szerint a ló és a vadló egyazon faj, az Equus ferus eltérő alfajai. Ebben az esetben a ló fogalmát tágabban használjuk, amelybe beleértjük a vadlovat is, amelytől a háziasított alfajt a házi ló névvel különböztetjük meg (Equus ferus caballus).</span></li>
         <li><img src="malac.jpg" width="250" height="250" title="malac" onmouseover="play(this)" onmouseleave="stop()"><span>A házisertés, sertés vagy disznó (Sus scrofa domestica) a disznófélék családjába tartozó vaddisznó (Sus scrofa) háziasított formája. Eurázsiából származik. A köznyelv gyakran falánk és piszkos állatként említi. Viszonylag magas intelligenciával rendelkezik. Lábain négy-négy ujja van, melyek közül a középső két nagy ujjának patáin jár. A disznó mindenevő, tehát növényeket és állatokat egyaránt fogyaszt. Természetközeli élőhelyen tartva táplálékának egy jelentős részét a talajból túrja ki, így fogyaszt pl. rovarlárvákat, férgeket, gumókat és gombákat is. Jó szaglása miatt szarvasgomba keresésére is használható.  44 foga van, zápfogai gumósak.</span></li>
        </ul>
        </div>
        <div id="galleryy">
        <ul>
         <li><img src="liba.jpg" width="250" height="250" title="liba" onmouseover="play(this)" onmouseleave="stop()"><span>A házilúd az egyik legrégebben háziasított baromfi. Az európai fajtákat (Anser anser domestica) a nyári lúd (Anser anser), az ázsiaiakat és amerikaiakat a bütykös lúd (Anser cygnoides, Cygnopsis cygnoides) háziasításával hozták létre. A lúd szinonimája a közismert liba elnevezés.</span></li>
         <li><img src="csirke.jpg" width="250" height="250" title="csirke" onmouseover="play(this)" onmouseleave="stop()"><span>A házityúk (Gallus gallus domesticus) a bankivatyúk háziasított változata, amely a tyúkalakúak (Galliformes) rendjébe és a fácánfélék (Phasianidae) családjába tartozó faj, gazdaságilag a baromfikhoz sorolják őket. Mind húsát, mind tojásait előszeretettel fogyasztják az emberek. Mára számos tyúkfajtát tenyésztettek ki. A gall kakas, mint nemzeti szimbólum szerepel Franciaországban.</span></li>
         <li><img src="birka.jpg" width="250" height="250" title="birka" onmouseover="play(this)" onmouseleave="stop()"><span>A juh vagy birka (Ovis aries aries vagy Ovis aries) az ember által egyik legrégebben háziasított állatfaj, melynek gyapja, teje és húsa is felhasználható. A párosujjú patások rendjébe tartozik.
A juh kérődző állat és szinte a füvön is megél – ezért lett a gyengébb legelők első számú hasznosítója. Természetes körülmények között is könnyen szaporodik. Amerikába először a spanyolok vitték a 16. században.
</span></li>      
      </ul>
   </div>
   	<div><footer>Támogatta a falu ©</footer></div>
        <script type="text/javascript">
        var audio;
            function play(v){
            audio = document.getElementById(v.title);
            audio.play();
                 }
                 function stop(){
                   audio.pause();
                 }

         </script>
</body>
</html>/*