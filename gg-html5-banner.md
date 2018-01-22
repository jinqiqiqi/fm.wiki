## 如何创建HTML5 Banner
### 准备工作
1. 将所有banner相关内容全部上传至七牛，建议七牛上新开一个存储空间，方便管理。然后为了尽量不在原有代码上修改，请先将index.html和css文件备份一份。注意有些图片可能会上传失败，因为文件名里包含特殊字符，或者太长，修改一下文件名再上传，但是要记住在html里也修改成修改过的文件名。
2. 新建一个文件，将css内容复制到这个新文件里，开头加上```<style>```，最后加上```</style>```。然后取名，保存。目前给他取名为styles\_and_scripts.txt。
3. 在styles\_and_scripts.txt里把main的position改成relative

	原先是
	
   ```
   #main {
		position:absolute;
   ```
   
   修改成
   
   ```
   #main {
		position:relative;
   ```
   
4. 本地打开html文件，找出所有脚本内容，基本都是以````<script>````开头的，包括一行的和整块的，比如：

	```
	<script src="https://s0.2mdn.net/ads/studio/Enabler.js" type="application/javascript"></script>
	```
    
    ```
    <script type="text/javascript">
			// Store main clicktag variable.
			var clickTag="http://www.analog.com";

			// Store plays for loop.
			var plays = 0;
			var maxPlays = 1;
				
			...
			...
			...	
				
			function resetCollapsedAnim() {
				var t2 = new TimelineMax({onComplete:startCollapsedAnim});
				currentTL = t2;
			}
	</script>
    ```
    
5. 将所有script内容复制到styles\_and_scripts.txt里。然后从原html里删除。
6. 将html里除了```<body>```之外的内容全部删除。然后把```<body>```标签删除，只保留内容。
7. 修改html里图片引用，全部换成七牛的图片外链。比如：

    原先是：
    
    ```
    <img id="animation_bg_rings" src="animation_bg_rings.png" />
    ```
    
    修改成
    
    ```
    <img id="animation_bg_rings" src="http://oy3ys7hlf.bkt.clouddn.com/animation_bg_rings.png" />
    ```

   如果刚才上传七牛修改过文件名，这里要记得用修改过的文件名。
8. 修改html里第一行的onclick内容

   原先是:
   
   ```
   <div id="main" class="clickable" onclick="adBasicExit()">
   ```
   修改成:
   
   ```
   <div id="main" class="clickable" onclick="Enabler.exitOverride('Background Exit','{clickurl}')">
   ```

9. 目前状态。

    index.html：

    ```
    <div id="main" class="clickable" onclick="Enabler.exitOverride('Background Exit','{clickurl}')">
			<div id="frame">

				<div id="animation">
					<img id="animation_bg" src="http://oy3ys7hlf.bkt.clouddn.com/animation_bg.jpg" />
					<img id="animation_bg_rings" src="http://oy3ys7hlf.bkt.clouddn.com/animation_bg_rings.png" />
					<div id="animation_drone1">
						<img src="http://oy3ys7hlf.bkt.clouddn.com/animation_drone1.png" />
						<img id="http://oy3ys7hlf.bkt.clouddn.com/animation_drone1_rings.png" src="http://oy3ys7hlf.bkt.clouddn.com/animation_drone1_rings.png" />
					</div>
					<div id="animation_drone2">
						<img src="http://oy3ys7hlf.bkt.clouddn.com/animation_drone2.png" />
						<img id="http://oy3ys7hlf.bkt.clouddn.com/animation_drone2_rings.png" src="http://oy3ys7hlf.bkt.clouddn.com/animation_drone2_rings.png" />
					</div>
				</div>

				<div id="slide">
					<div id="slide_bg"></div>
					<div id="slide_logo">
						<img id="slide_logo_type" src="http://oy3ys7hlf.bkt.clouddn.com/adilogo_type_640x480.png" />
						<img id="slide_logo_tagline" src="http://oy3ys7hlf.bkt.clouddn.com/adilogo_tagline_640x480.png" />
					</div>
					<img id="text_1" src="http://oy3ys7hlf.bkt.clouddn.com/text_1.png" />
					<img id="text_2" src="http://oy3ys7hlf.bkt.clouddn.com/text_2.png" />
					<img id="text_3" src="http://oy3ys7hlf.bkt.clouddn.com/text_3.png" />
					<img id="text_4" src="http://oy3ys7hlf.bkt.clouddn.com/text_4.png" />

					<img id="text_cta" src="http://oy3ys7hlf.bkt.clouddn.com/text_cta.png" />
				</div>

			</div>
    </div>

    ```
    
    styles\_and_scripts.txt
    
    ```
    <style>
	@charset "utf-8";
	body {
		background:#fff;
	}
	#frame img {
		position:absolute;
	}
	#main {
		position:relative;
		left:0px;
		top:0px;
		width:640px;
		height:480px;
	}
	#frame {
		position:absolute;
		left:0px;
		top:0px;
		width:638px;/*width & height 2px less than total*/
		height:478px;
		overflow:hidden;
		background:#000;
		border:1px solid rgb(51, 51, 51);
	}
	.clickable {
		cursor:pointer;
	}

	#slide_bg {
		position: absolute;
		left: 0;
		top: 0;
		width:638px;
		height:478px;
		background-color: #7c4a8b;
		opacity: 0.9;
	}
	#slide_logo {
		position: absolute;
		left: 144px;
		top: 165px;
	}
	#slide_logo_type {
		width: 353px;
		height: auto;
	}
	#slide_logo_tagline {
		position: absolute;
		top: 92px;
		width: 353px;
		height: auto;
	}

	#text_1 {
		width: 153px;
		height: auto;
		opacity: 0;
		left: 28px;
		top: 135px;
	}
	#text_2 {
		width: 225px;
		height: auto;
		opacity: 0;
		left: 28px;
		top: 135px;
	}
	#text_3 {
		width: 349px;
		height: auto;
		opacity: 0;
		left: 28px;
		top: 135px;
	}
	#text_4 {
		width: 577px;
		height: auto;
		opacity: 0;
		left: 28px;
		top: 135px;
	}
	#text_cta {
		width: 210px;
		height: auto;
		opacity: 0;
		right: 30px;
		top: 25px;
	}

	#animation {
		position: absolute;
		width: 848px;
		height: 480px;
		top: 0;
		left: 0;
		opacity: 0;
	}

	#animation_bg {
		width: 848px;
		height: 480px;
	}

	#animation_bg_rings {
		width: 848px;
		height: 480px;
	}

	#animation_drone1 {
		position: absolute;
		width: 195px;
		height: 191px;
		top: 184px;
		left: 362px;
	}

	#animation_drone2 {
		position: absolute;
		width: 91px;
		height: 93px;
		top: 282px;
		left: 162px;
	}
    </style>
    <script src="https://s0.2mdn.net/ads/studio/Enabler.js" type="application/javascript"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/1.18.0/TweenMax.min.js" type="application/javascript">            
    </script>
            <script type="text/javascript">
          // Store main clicktag variable.
			var clickTag="http://www.analog.com";

			// Store plays for loop.
			var plays = 0;
			var maxPlays = 1;

			// Keep current timeline.
			var currentTL;
			// Store main timeline.
			var mainTL;

			window.onload = function() {
				if (Enabler.isInitialized()) {
					init();
				} else {
					Enabler.addEventListener(studio.events.StudioEvent.INIT, init);
				}
			};

			function init() {
				if (Enabler.isPageLoaded()) {
					politeInit();
				} else {
					Enabler.addEventListener(studio.events.StudioEvent.PAGE_LOADED, politeInit);
				}
			};

			function politeInit() {
				initCollapsedAnim();
			}

			function adBasicExit() {
				Enabler.exitOverride('Background Exit', clickTag);
			}

			function initCollapsedAnim() {
				mainTL = new TimelineMax();
				animationTL = new TimelineMax({onComplete:loopCollapsedAnim});
				animationRingsTL = new TimelineMax();
				animationDrone1TL = new TimelineMax();
				animationDrone2TL = new TimelineMax();
				animationDrone1RingsTL = new TimelineMax();
				animationDrone2RingsTL = new TimelineMax();
				currentTL = mainTL;

				mainTL
				.to(slide_logo_tagline, 0.5, {opacity: 0, delay: 0.5})
				.to(slide_logo, 0.5, {top: '25px', left: '30px', scale: 0.52}, '-=0.5')
				.to(slide_bg, 0.5, {width: '237px', height: '107px'}, '-=0.5')

				.to(slide_bg, 0.25, {ease: Power2.easeIn, width: '640px', height: '202px', delay: 0.25})
				.to(text_1, 0.25, {opacity: 1})
				.to(text_1, 0.25, {opacity: 0, delay: 2})
				.to(slide_bg, 0.25, {width: '237px', height: '107px'})

				.to(slide_bg, 0.25, {ease: Power2.easeIn, width: '640px', height: '202px', delay: 0.25})
				.to(text_2, 0.25, {opacity: 1})
				.to(text_2, 0.25, {opacity: 0, delay: 2})
				.to(slide_bg, 0.25, {width: '237px', height: '107px'})

				.to(slide_bg, 0.25, {ease: Power2.easeIn, width: '640px', height: '202px', delay: 0.25})
				.to(text_3, 0.25, {opacity: 1})
				.to(text_3, 0.25, {opacity: 0, delay: 2})
				.to(slide_bg, 0.25, {width: '237px', height: '107px'})

				.to(slide_bg, 0.25, {ease: Power2.easeIn, width: '640px', height: '480px', delay: 0.25})
				.to(text_4, 0.25, {opacity: 1})
				.to(text_cta, 0.25, {opacity: 1}, '-=0.25')

				.pause();

				animationTL
				.set(animation, {x: '0', y: '0', scale: '1', transformOrigin:'left top', rotationZ: 0.01})//smoothes translation.
				.set(animation_drone1, {scale: '1.4', rotationZ: 0.01})//smoothes translation.
				.set(animation_drone2, {scale: '1.4', rotationZ: 0.01})//smoothes translation.
				.to(animation, 0.25, {opacity: 1})
				.to(animation, 12.75, {ease: Power1.easeInOut, x: '-208', y: '0', scale: '1'});

				animationRingsTL
				.to(animation_bg_rings, 1, {opacity: 0, repeat: 12, yoyo: true});

				animationDrone1RingsTL
				.to(animation_drone1_rings, 1, {opacity: 0, repeat: 12, yoyo: true});

				animationDrone2RingsTL
				.to(animation_drone2_rings, 1, {opacity: 0, repeat: 12, yoyo: true});

				animationDrone1TL
				.to(animation_drone1, 12.5, {ease: Power0.easeNone, x: -150, y: 20, scale: 1, rotationZ: 20});

				animationDrone2TL
				.to(animation_drone2, 12.5, {ease: Power0.easeNone, x: -60, y: 10, scale: 1, rotationZ: -10});

				startCollapsedAnim();
			}

			function startCollapsedAnim() {
				plays++;
				mainTL.play(0);
				animationTL.play(0);
				animationRingsTL.play(0);
				animationDrone1TL.play(0);
				animationDrone2TL.play(0);
				animationDrone1RingsTL.play(0);
				animationDrone2RingsTL.play(0);
			}

			function loopCollapsedAnim() {
				if(plays < maxPlays) {
					setTimeout(resetCollapsedAnim, 10);
				} else {
					animationRingsTL.pause();
					animationDrone1RingsTL.pause();
					animationDrone2RingsTL.pause();
				}
			}

			function resetCollapsedAnim() {
				var t2 = new TimelineMax({onComplete:startCollapsedAnim});
				currentTL = t2;
			}
			
    </script>
    ```
#### 注意事项
1. 有些js是在body里加的onload，比如这样：
```
<body onload="init();" style="margin:0px;">
```
我们还是照常把body整个去了，然后在init函数上面外部加上
```
window.onload = function() {
	init();
};
```
记住这里修改的是style_and_scripts.txt里的内容，一会儿需要一并复制进advanced页面的。

### 创建Banner
1. 进入 gg.eefocus.com,，进入需要创建Banner的Campaign里，选择“新建banner”。
2. 填入相关参数。banner类型选择SupplyFrame HTML Banner - url

	![](http://ourn452f7.bkt.clouddn.com/banner1.png)
	
3. 保存。
4. 进入 advanced（这时候可能页面会有些奇怪，没事），将styles\_and_scripts.txt 粘贴在第一个框里。

    ![](http://ourn452f7.bkt.clouddn.com/banner2.png)
    
    ![](http://ourn452f7.bkt.clouddn.com/banner3.png)

5. 保存
    
