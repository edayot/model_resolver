# CHANGELOG



## v2.1.0 (2026-12-28)

### Feature

* feat: ✨ Add a gui_lighting option with a studio light (#24)

* feat: ✨ Add a gui_lighting option with a studio light

* test: ✅ Type the lighting style in the test helper

* babago

---------

Co-authored-by: edayot &lt;pro.e.dayot@gmail.com&gt; ([`3588eea`](https://github.com/edayot/model_resolver/commit/3588eeaed25f6d63ccc6f1281cd9bd277b69c804))


## v2.0.0 (2026-12-27)

### Breaking

* feat!: v2 (#23)

* start v2

* a

* on push

* fix test

* fix item model resolution

* github.io

* more perf

* update tests

* normalizing

* chore: setup for macos + bugfix windows

* enchantement glint

* review fable

* black

* invisible window

* don&#39;t upload artefacts

* rerun action

* chore: fix action

* with tests

* chore: update tests

* fix: make render snapshots pass on CI&#39;s Mesa

- draw fluid quads as two triangles split like the game (0 1 2, 2 3 0):
  sloped water tops aren&#39;t planar and GL_QUADS lets each driver pick the
  diagonal
- compare render snapshots on premultiplied colors, so rounding in
  translucent pixels isn&#39;t amplified by 255 / alpha
- don&#39;t count a silhouette that grows or shrinks by one pixel (edges
  through pixel centres) as a silhouette change, only as changed pixels
- add the potions data pack snapshot, which was an empty directory

* upload dist

* fix ligntning problem on windows ([`0481415`](https://github.com/edayot/model_resolver/commit/048141503c1793cf0c6c73d61217117f9dc40d2e))


## v1.16.1 (2026-10-26)

### Fix

* fix: animated frame path format (#22)

* fix: animated frame path format

* perf: faster apply_palette

* fix: minimum animated_path_padding per animation

---------

Co-authored-by: edayot &lt;pro.e.dayot@gmail.com&gt; ([`613cca8`](https://github.com/edayot/model_resolver/commit/613cca8969240fa53fd053abff1c160edffe6dbd))


## v1.16.0 (2026-10-25)

### Feature

* feat: resolving palettes ([`23890d7`](https://github.com/edayot/model_resolver/commit/23890d71f641d9f8fd3c0e89aa50d39edce447c7))

* feat: upgrade to a better PackGetter ([`30503c2`](https://github.com/edayot/model_resolver/commit/30503c2b7cbd643a3507069deb9c7bb1a66cb487))

* feat: expose animation duration ([`702d6d9`](https://github.com/edayot/model_resolver/commit/702d6d917bf55c8c4724ce3221e75ab083000f35))

* feat: animated_path_padding ([`b2fac75`](https://github.com/edayot/model_resolver/commit/b2fac757ce4f5178a0c98a03cd394e8d9ad21d3e))

### Unknown

* fix type issue ([`5129e0a`](https://github.com/edayot/model_resolver/commit/5129e0a7f75cfca61022bb3bf624b5e464b8befb))

* fixes ([`760c2e8`](https://github.com/edayot/model_resolver/commit/760c2e81c5928788c236a25e768d18270e7bad95))

* fixes ([`1727a80`](https://github.com/edayot/model_resolver/commit/1727a803e37a9a300f05901e2cf23c2ce1610351))

* bump minecraft version ([`91e4fef`](https://github.com/edayot/model_resolver/commit/91e4fef95976eb315b4b43c9a4f30a66e3e3a84a))

* copy display options ([`fd2c3ed`](https://github.com/edayot/model_resolver/commit/fd2c3ed5fab1c5d93beabe8e02b53bdae85f8bbf))

* woosh ([`b99df18`](https://github.com/edayot/model_resolver/commit/b99df1853517423a428a9eedf8d80e4215a8dbd3))

* add variant fallback ([`e9fa235`](https://github.com/edayot/model_resolver/commit/e9fa2352b06aadd05125de822029f272e34d5269))


## v1.15.2 (2026-03-24)


## v1.15.1 (2026-03-24)

### Chore

* chore: exclude test snapshots folder in pypi release ([`f4440a4`](https://github.com/edayot/model_resolver/commit/f4440a479bdf29960161fd46de0004d5056a1105))


## v1.15.0 (2026-03-22)

### Chore

* chore: try macos ([`6fa155e`](https://github.com/edayot/model_resolver/commit/6fa155e55c7c511da44945852b84f116ae1e330e))

* chore: test run in CI and see how it goes ([`667efae`](https://github.com/edayot/model_resolver/commit/667efaee28e48386a0e1e2be01bc4c05fb662fff))

* chore: update to java 25 ([`f5d8bcd`](https://github.com/edayot/model_resolver/commit/f5d8bcd6d879b96eb4a561e99fabf919ee0ce343))

### Feature

* feat: add support for all chest_type ([`e3b34e3`](https://github.com/edayot/model_resolver/commit/e3b34e3d2ecacaf0d1be3b045dbff62d904db70f))

* feat: transformation model ([`a2fd34d`](https://github.com/edayot/model_resolver/commit/a2fd34d6c0948ffd669f0ffa1fb29b35df6e79d4))

* feat: multi rotation using stoupy ray gun ([`2b8bd86`](https://github.com/edayot/model_resolver/commit/2b8bd865c2695d2da445e16df189abef51c4cbbe))

* feat: update to new sprite format ([`d478c31`](https://github.com/edayot/model_resolver/commit/d478c31a9db07265af4f9daafce082eaf6bd929d))

### Unknown

* sulker boxxx ([`8924c83`](https://github.com/edayot/model_resolver/commit/8924c83cc108db34cb2554218a2b206f9636cbe8))

* bed &amp; banner colors ([`d2b1b0c`](https://github.com/edayot/model_resolver/commit/d2b1b0c16c7247ef3158fa2ed728d3fba8ce1742))

* banner &amp;conduit &amp; shulker ([`8e2eab1`](https://github.com/edayot/model_resolver/commit/8e2eab1819ffbf1172d13b56578f628291364d1b))

* feat wall banner and more accurate banners in general ([`04c718d`](https://github.com/edayot/model_resolver/commit/04c718dd60cb2afcdf9f822d8d50f577be3e3636))

* copper chest to structure renders ([`eeb181b`](https://github.com/edayot/model_resolver/commit/eeb181b5a0da912b28a54a0bef03c8f0ac5a58ee))

* disable test ([`8e9611a`](https://github.com/edayot/model_resolver/commit/8e9611a35652bb4620bb2ac62f3321dc71b07b2f))

* encore ([`e41d3b7`](https://github.com/edayot/model_resolver/commit/e41d3b782cad286766770de5d47482eb5af447c3))

* ujuj ([`632d96d`](https://github.com/edayot/model_resolver/commit/632d96de24039280743c11b5ca4dbf45baaac7f9))

* hoping ([`3ba5b6e`](https://github.com/edayot/model_resolver/commit/3ba5b6ead4f0bbaf4bb45b3ca5771acb67e7ee0a))

* trying ([`0a118b2`](https://github.com/edayot/model_resolver/commit/0a118b2e94e5c958017cc328f9249b63de8b57e4))

* macos ([`d719029`](https://github.com/edayot/model_resolver/commit/d719029790a48794f8e726ca65abeaa2c80b793e))

* rollback ([`d673b83`](https://github.com/edayot/model_resolver/commit/d673b83e2ab4f99e278bb76d5a96f45a31e05266))

* uv ([`1b06b2d`](https://github.com/edayot/model_resolver/commit/1b06b2dce42a5b825507966eed28b0d75e08710b))


## v1.14.2 (2026-02-11)

### Fix

* fix: changes according to 26-1-snapshot-2 ([`3a6f5b0`](https://github.com/edayot/model_resolver/commit/3a6f5b058a08cb26ff7f3513bd9a6b64e1a931e8))


## v1.14.1 (2026-02-11)

### Fix

* fix: adding as a fallback ([`56eb9a5`](https://github.com/edayot/model_resolver/commit/56eb9a589fb39f0e00fb42f595fb3b4bc1f8bc3b))


## v1.14.0 (2026-02-11)

### Fix

* fix: account for new snapshot components location ([`5965686`](https://github.com/edayot/model_resolver/commit/596568694cbbde8b0e907803e1ef95f849c1cc3d))

### Unknown

* ds ([`995c5da`](https://github.com/edayot/model_resolver/commit/995c5da3abdea99b6a2fa3456531920881e65937))

* remove uneccesarry deps ([`c95772c`](https://github.com/edayot/model_resolver/commit/c95772c829a147ec6c92d0524e80ffd8000bba57))


## v1.13.0 (2025-12-14)

### Chore

* chore: update python ([`35011a2`](https://github.com/edayot/model_resolver/commit/35011a2a26f6697d0b00bf19f065407687996576))

### Unknown

* update ([`9419e01`](https://github.com/edayot/model_resolver/commit/9419e01ece1c49a797c414079be5760dc4db44fa))


## v1.12.2 (2025-11-29)

### Unknown

* woosh ([`aed14a6`](https://github.com/edayot/model_resolver/commit/aed14a6da049243a9af1be3d0b507aada2f7ff5b))


## v1.12.1 (2025-11-29)

### Chore

* chore: deps ([`c4370fc`](https://github.com/edayot/model_resolver/commit/c4370fca5e4779186fbde0e81e16ee77e5e1c467))

### Unknown

* Insert logo image in README

Added a logo image to enhance the README visual appeal. ([`bffc138`](https://github.com/edayot/model_resolver/commit/bffc1381438d49e93e5b0d345a5fa83eb4840b22))


## v1.12.0 (2025-11-21)

### Feature

* feat: add `minecraft:single` type in resolve_altas (#20)

* feat: add resource and sprite fields to AtlasDict; enhance texture mapping in resolve_altas

* refactor code

---------

Co-authored-by: edayot &lt;pro.e.dayot@gmail.com&gt; ([`f804b57`](https://github.com/edayot/model_resolver/commit/f804b57401f4ebffbe48f8b78300363c82054423))

### Fix

* fix: remove useless generics ([`1021cbf`](https://github.com/edayot/model_resolver/commit/1021cbfbefb3205febe3fe4bc9bca6e9af83f378))


## v1.11.2 (2025-11-01)

### Fix

* fix: bed rendering ([`67db714`](https://github.com/edayot/model_resolver/commit/67db71446d341b84b0759add3a0cf3489ca847e8))

* fix: item generated with layer conflit ([`6783a2d`](https://github.com/edayot/model_resolver/commit/6783a2d81d8ed87e9d5fbe3585ba4f13f578a3a9))

### Unknown

* o ([`65eb959`](https://github.com/edayot/model_resolver/commit/65eb959b92b527bb66706dc257e16506df67b18e))

* wip copper golem ([`ea660ee`](https://github.com/edayot/model_resolver/commit/ea660eefa669a06b6935f195b0a8e1ea0c650224))


## v1.11.1 (2025-10-12)

### Chore

* chore: update deps ([`b1dfa8c`](https://github.com/edayot/model_resolver/commit/b1dfa8c4b9533748774c2c903122aeaa33313781))

* chore: update tests ([`938ce55`](https://github.com/edayot/model_resolver/commit/938ce55d277524f770860649340787ecfa77984f))

* chore: py.typed ([`cf82c58`](https://github.com/edayot/model_resolver/commit/cf82c58af8ec3ab9ddb143f0c6e781c5bf24a6e2))

### Feature

* feat: return the task when adding it to the render ([`1e8f77d`](https://github.com/edayot/model_resolver/commit/1e8f77d04576257efaa42319ceee46db895ccfac))

* feat: customize item model resolving ([`fb6e1c5`](https://github.com/edayot/model_resolver/commit/fb6e1c52e33870fc40d92b6f9737074368f0975c))

### Fix

* fix: #18 ([`48e9269`](https://github.com/edayot/model_resolver/commit/48e926906a1d442ab31f2cdac606d013933a010e))

* fix: getter class #17 ([`1a42d3b`](https://github.com/edayot/model_resolver/commit/1a42d3bcae7dc659e39fb086e06e6621df8f3b51))

### Style

* style: better typing ([`7a1f2ad`](https://github.com/edayot/model_resolver/commit/7a1f2ad73b20f953044c7147fa76bea6badef150))

### Unknown

* save animated task in parent class ([`ef921c0`](https://github.com/edayot/model_resolver/commit/ef921c0f3c129a077c7f99956cc1508a09103b77))

* #16 ([`f48c8dc`](https://github.com/edayot/model_resolver/commit/f48c8dce7492eeff59bcbdf9aed3902156b874cd))


## v1.11.0 (2025-08-06)

### Chore

* chore: black ([`208c721`](https://github.com/edayot/model_resolver/commit/208c721c1d302ca7aaa4da745516f55a5c22c5bf))

* chore: setup java on windows ([`93be86d`](https://github.com/edayot/model_resolver/commit/93be86dc45a7932a22bf230ffcd40d4e670320e8))

* chore: pyright and black ([`12dd0ff`](https://github.com/edayot/model_resolver/commit/12dd0ffc63346d66a60635665a5cc3fbdee78fe7))

### Feature

* feat: source field and new copper golem statue ([`f4df149`](https://github.com/edayot/model_resolver/commit/f4df149eeaa5b00f122d3d6e0b6c5f6ae8d94005))

### Style

* style: black ([`9fc7985`](https://github.com/edayot/model_resolver/commit/9fc7985985361f052af8afb337fe6a82c94f192d))

* style: black ([`ac3da65`](https://github.com/edayot/model_resolver/commit/ac3da65f0d9ee68242942d00f17d6a786fb60343))

* style: run black ([`384c68e`](https://github.com/edayot/model_resolver/commit/384c68e932ab6abe01410176010d4a1d5d786d95))


## v1.10.0 (2025-07-14)

### Feature

* feat: trident #12 ([`36ae440`](https://github.com/edayot/model_resolver/commit/36ae440dafd4dd01b60a4f04320ace29a975363c))

### Fix

* fix: bed uv mapping ([`9ab1f66`](https://github.com/edayot/model_resolver/commit/9ab1f66d9374eea0cede3a2cd15c9b15bfe6f0c4))


## v1.9.0 (2025-07-13)

### Chore

* chore: update tests ([`f78bbfe`](https://github.com/edayot/model_resolver/commit/f78bbfe0b769e3385ca15f1e2aa9945959ade993))

### Feature

* feat: missingno texture ([`d655684`](https://github.com/edayot/model_resolver/commit/d655684e1f4ed0b3c7f4232294e37a33e0c7d309))

* feat: hanging signs #12 ([`0038337`](https://github.com/edayot/model_resolver/commit/00383373ec93f51c41a0400e64d8713bd6da0488))

* feat: adding decorated pots

Co-authored-by: tryashtar &lt;tryashtar@gmail.com&gt; ([`0a65230`](https://github.com/edayot/model_resolver/commit/0a65230e7115cca1316c80d20b026e4dd2afdb70))

* feat: adding bed special

Co-authored-by: tryashtar &lt;tryashtar@gmail.com&gt; ([`8db490d`](https://github.com/edayot/model_resolver/commit/8db490d3e15ea822b9d7a4fcfbd9256cdfdc5752))

* feat: more precise shield rendering ([`ebe1d22`](https://github.com/edayot/model_resolver/commit/ebe1d22e8441c5577ec464d95028db41a8e94b36))

### Fix

* fix: placing ([`84da8d1`](https://github.com/edayot/model_resolver/commit/84da8d1e98a8e44156f241409240aeeee571fed0))

### Style

* style: format ([`1651797`](https://github.com/edayot/model_resolver/commit/1651797b8a7e7695b63bef58e2a9ac7d870543eb))

### Unknown

* more logging ([`d327628`](https://github.com/edayot/model_resolver/commit/d327628a713ce0ff6a98de2595d5374839d5a2e2))

* wip: banners ([`c50a87b`](https://github.com/edayot/model_resolver/commit/c50a87b0aba5480f725038503346ed95a414a9b0))


## v1.8.3 (2025-07-10)

### Fix

* fix: #14 all caches are now separated ([`e5a6404`](https://github.com/edayot/model_resolver/commit/e5a64041268c8f2464d27acf06aed2c6af893fcb))


## v1.8.2 (2025-06-09)

### Fix

* fix: dragon head are smaller ([`e8f3b5d`](https://github.com/edayot/model_resolver/commit/e8f3b5deea4a45b4a01e9ee16dc545674827e196))


## v1.8.1 (2025-06-04)

### Feature

* feat: start sign special ([`c7a2ecc`](https://github.com/edayot/model_resolver/commit/c7a2ecc61f499f311ace61f6329a256462b728ed))

### Fix

* fix: clear the cache ([`aa4217d`](https://github.com/edayot/model_resolver/commit/aa4217d5b52cf8e23300df424a6c4fd207533b36))

### Unknown

* fis: custom data data component predicate now accept nbt string ([`5eea12e`](https://github.com/edayot/model_resolver/commit/5eea12eef7e85b9c3e1913045368cedf88083c50))


## v1.8.0 (2025-05-29)

### Feature

* feat: special rendering for structure ([`326e2a4`](https://github.com/edayot/model_resolver/commit/326e2a4fd506afa3562f6d97adc3edf8efe83b1b))

* feat: display option as a option ([`0154b7b`](https://github.com/edayot/model_resolver/commit/0154b7b9fad883c8aa204ca5177b9694e0fbd821))

### Fix

* fix: logging ([`2bc6947`](https://github.com/edayot/model_resolver/commit/2bc694753e03c88802187673fb53d006185a11ba))

### Style

* style: format.sh ([`01cba94`](https://github.com/edayot/model_resolver/commit/01cba94a9f77d2f22eef1ddb2075441670cb2663))


## v1.7.1 (2025-05-28)

### Fix

* fix: special model ([`9033cdd`](https://github.com/edayot/model_resolver/commit/9033cdd01fb926e7a22b6f785a1b919e7d4c5ae0))


## v1.7.0 (2025-05-28)

### Feature

* feat: special type for heads with 1.21.6-pre1 ([`926b3e5`](https://github.com/edayot/model_resolver/commit/926b3e5826131d8e2ad9663641e65663c87ec0b1))


## v1.6.0 (2025-05-25)

### Chore

* chore: update tests ([`316abac`](https://github.com/edayot/model_resolver/commit/316abacdf66d77c7592b1a7a88e4df9ed61333b0))

* chore: update tests ([`a12e83f`](https://github.com/edayot/model_resolver/commit/a12e83fae9e7fe4c1b4088a4883a9ec5ea0af086))

### Feature

* feat: animated structures ([`595424a`](https://github.com/edayot/model_resolver/commit/595424a5a372bb5f88671ed589b796e8f8995c84))

### Unknown

* new animation type ([`f219db0`](https://github.com/edayot/model_resolver/commit/f219db0669ba533c79865bcf7ca0119cae0e3005))


## v1.5.1 (2025-05-17)

### Unknown

* fis: framerate work ([`20bb558`](https://github.com/edayot/model_resolver/commit/20bb558a3a95884ae426b729b3a67716d0a7b979))


## v1.5.0 (2025-05-17)

### Feature

* feat: export as webp now support custom framerate ([`3ba22b1`](https://github.com/edayot/model_resolver/commit/3ba22b11f90d5357f6b2e813cf5be572a9c801a0))

* feat: export as gif option ([`a418ed9`](https://github.com/edayot/model_resolver/commit/a418ed9da0a6e92f30f0a6d42f58fa1f3335ad4c))

* feat: taking account interpolation ([`c2cfb2e`](https://github.com/edayot/model_resolver/commit/c2cfb2ea050752bab214f1f72ce625b0427dec9e))

### Fix

* fix: decrease memory usage by saving to png before saving images ([`eee5a0a`](https://github.com/edayot/model_resolver/commit/eee5a0a39ee03b0f956777626ef59a9edbc4a3a5))

* fix: refix ([`a3a8aec`](https://github.com/edayot/model_resolver/commit/a3a8aec15deb75543af941265fd5a6265012fabe))

* fix: typo ([`8bf2720`](https://github.com/edayot/model_resolver/commit/8bf2720e034c2eafd7b2ea804ca94abc27efe7cc))

### Performance

* perf: ItemModel in no longer a recursive type ([`2462169`](https://github.com/edayot/model_resolver/commit/2462169912447bf33dd35a0f3b063d83c19132b9))

### Style

* style: run black ([`995f2bc`](https://github.com/edayot/model_resolver/commit/995f2bcb2383237c994f1c1fee13293d1013baf0))

### Unknown

* better caching and usage of root model ([`6bd1447`](https://github.com/edayot/model_resolver/commit/6bd1447d1e6bb7e1818a1c6e6ee18061972f3990))


## v1.4.1 (2025-04-08)

### Fix

* fix: import error ([`61901ec`](https://github.com/edayot/model_resolver/commit/61901ec0add6a79aa53b7dc6846107e31257c522))

* fix: bash script ([`d25e953`](https://github.com/edayot/model_resolver/commit/d25e9530a6a797ad5c2296a4a30964a6d1b321f8))

* fix: action can run bash script ([`60e22c7`](https://github.com/edayot/model_resolver/commit/60e22c7d4785eb42909b2988cabb4c32ff30e5a3))

### Unknown

* ff ([`deca59c`](https://github.com/edayot/model_resolver/commit/deca59cc71fb782396c55dd9992317aa798d5f11))

* ss ([`c6692aa`](https://github.com/edayot/model_resolver/commit/c6692aa5ffae3177b9b188ddd8b0091d9246eef5))


## v1.4.0 (2025-04-06)

### Feature

* feat: more data component predicate ([`61b1b7a`](https://github.com/edayot/model_resolver/commit/61b1b7a1d11a0e6363c6cc862a7e4b61b8debc9d))

* feat: new item model components condition ([`3c6404c`](https://github.com/edayot/model_resolver/commit/3c6404ce037a1ad799240ca27e06d39a569f157a))

### Unknown

* nested dict value predicate ([`6ca5357`](https://github.com/edayot/model_resolver/commit/6ca5357896eb78fe22f59c2fcca223c4ec1c9bd7))


## v1.3.0 (2025-03-15)

### Chore

* chore: fix cache in release workflow ([`cb99d30`](https://github.com/edayot/model_resolver/commit/cb99d308cda2f2a9bd72836e0ebb0210169a74b1))

* chore: articfact ([`e3ebf9d`](https://github.com/edayot/model_resolver/commit/e3ebf9d064992f4e5402fa538cec23bb1df56051))

* chore: try macos ([`756c311`](https://github.com/edayot/model_resolver/commit/756c3111473be04a57ef7b8e1686f03073e5d420))

* chore: fix workflow ([`71e8a57`](https://github.com/edayot/model_resolver/commit/71e8a57b37348af1045b9620ec47e00a0f9bfec6))

* chore: try upgrade pyopengl ([`381682b`](https://github.com/edayot/model_resolver/commit/381682be5bdaaa1c6a4b62b114c4c75960de114c))

* chore: global and reusable action workflow ([`54effc0`](https://github.com/edayot/model_resolver/commit/54effc0f4176ee2f9c873ff42b512cec9c193968))

### Feature

* feat: wip on component matching ([`800f404`](https://github.com/edayot/model_resolver/commit/800f404845b58afc21df29cd2850966b975d2395))

### Fix

* fix: print ([`d1475dc`](https://github.com/edayot/model_resolver/commit/d1475dcbe9499bacef8ae08e3973e4cb81c272c6))

* fix: revert print ([`686d355`](https://github.com/edayot/model_resolver/commit/686d355b7a10965c0ac07b7db82e0ae318b0d82f))

* fix: temp ([`d13908b`](https://github.com/edayot/model_resolver/commit/d13908ba4c787afeae263ed0b46b6a5e81883190))

### Unknown

* fds ([`f5e4159`](https://github.com/edayot/model_resolver/commit/f5e4159530c46ed95dd16699335e97c95623c2f9))

* qdqs ([`ecc6272`](https://github.com/edayot/model_resolver/commit/ecc62725570c9a5726c2209583b6aad8979b99b1))

* dssd ([`b2a5e4f`](https://github.com/edayot/model_resolver/commit/b2a5e4fc294d97d6c2a107a59ad1dd85a38eeb39))

* dd ([`7312fa3`](https://github.com/edayot/model_resolver/commit/7312fa30fa3bb8959cf2ddd464b3cac2ef9638fa))

* minimal test ([`01861f8`](https://github.com/edayot/model_resolver/commit/01861f859a2948b7505f94e2b80add27637727ee))

* aaa ([`72e1926`](https://github.com/edayot/model_resolver/commit/72e1926be9d865ae0fa2f05fe67c06505002e857))

* eee ([`555eb87`](https://github.com/edayot/model_resolver/commit/555eb87a8575b8e3ce6e8da1345dc0f7a5fa6a22))

* rrr ([`88f7087`](https://github.com/edayot/model_resolver/commit/88f7087cf4fab9fc36ee8fe08b2134a494e2ab8c))

* mmh ([`010758c`](https://github.com/edayot/model_resolver/commit/010758c4c3744236eea2360e1017818b41f48679))

* bbbb ([`3769749`](https://github.com/edayot/model_resolver/commit/376974952b9d3b0c16e51414829baab229ccb44c))

* aaa ([`cdd18e4`](https://github.com/edayot/model_resolver/commit/cdd18e4373cb65ee74fa2d89acffc9e436e6d999))

* blabla ([`65fae15`](https://github.com/edayot/model_resolver/commit/65fae15a946c923e2ff69944b0c39886b97e1fbc))


## v1.2.1 (2025-01-24)

### Fix

* fix: paletted_permutations is a namespace id ([`fc478b5`](https://github.com/edayot/model_resolver/commit/fc478b5f98e579742cf5fc8c10493cebc045ccf4))


## v1.2.0 (2025-01-24)

### Chore

* chore: fix ([`41a4220`](https://github.com/edayot/model_resolver/commit/41a4220057641aa57d167bdf16eacb25a3701fe2))

* chore: update workflow ([`bb36baa`](https://github.com/edayot/model_resolver/commit/bb36baa94c3b666f3ddcd871d2ffe7b9df53cba1))

* chore: update tests ([`8b6724b`](https://github.com/edayot/model_resolver/commit/8b6724b186fd97e42f761c23d48f8a72facfbe84))

### Feature

* feat: centralized and locally minecraft generated data ([`4818a4d`](https://github.com/edayot/model_resolver/commit/4818a4dc0dac18e38f0f798deb232c9446adfe6a))

* feat: shield working #12 ([`da15391`](https://github.com/edayot/model_resolver/commit/da15391c8c397cd7b6072969c5a23260e8496073))

### Fix

* fix: default ([`94453cc`](https://github.com/edayot/model_resolver/commit/94453ccb3988d9c4306962e5ac5ee38e370e3e49))

* fix: animated textures are globalized ([`5fd016b`](https://github.com/edayot/model_resolver/commit/5fd016b238000fcf986f4fcc11ff0920bed5b9bf))

### Unknown

* wip shield ([`dc6c27c`](https://github.com/edayot/model_resolver/commit/dc6c27ca54c23b3baa3e7ec075556753abd48ef3))


## v1.1.0 (2024-12-24)

### Chore

* chore: resume normal testing ([`655928c`](https://github.com/edayot/model_resolver/commit/655928cd35387f712cac30a7716838a5368447db))

* chore: wip ([`ec2f610`](https://github.com/edayot/model_resolver/commit/ec2f6108c94663b54e451941c5e21ed8719bd2d1))

* chore: wip ([`3b9c49f`](https://github.com/edayot/model_resolver/commit/3b9c49f5d354e598ca8a73a82c240d626d685d99))

* chore: wip ([`8f2d887`](https://github.com/edayot/model_resolver/commit/8f2d88753c3453aa28a13813a601e546372944ee))

* chore: wip ([`ca1a55d`](https://github.com/edayot/model_resolver/commit/ca1a55d38d19d2904eb0a87c53932cd9a6dc0d69))

* chore: wip ([`94a0def`](https://github.com/edayot/model_resolver/commit/94a0def08197754760d109ebdfda76696332814a))

* chore: wip ([`a214047`](https://github.com/edayot/model_resolver/commit/a214047cb21b15edb6d7b81a3162e61d2de9778e))

* chore: wip ([`0e34643`](https://github.com/edayot/model_resolver/commit/0e346431a6f8e03dac43e2bc1b253c4e5c07abee))

* chore: wip ([`55b2aa1`](https://github.com/edayot/model_resolver/commit/55b2aa17f2e8b778e8a0af3138d636448331285a))

* chore: wip ([`f0af3e2`](https://github.com/edayot/model_resolver/commit/f0af3e2fe0a4e7c8c198f2d3f9733aba9461964b))

* chore: wip ([`b69cea1`](https://github.com/edayot/model_resolver/commit/b69cea1ac328d44dcb6cad6c3fac01e4e267eec8))

* chore: try run on macos latest ([`3fc3e76`](https://github.com/edayot/model_resolver/commit/3fc3e76df85dacfbaf4bf4073c06ccfcb432c889))

* chore: different zip compressing ([`ced3699`](https://github.com/edayot/model_resolver/commit/ced3699bd4afd0c203a81426e01d140306582b3a))

* chore: only building ([`4eb27f9`](https://github.com/edayot/model_resolver/commit/4eb27f9bb6c70eee51ee2640cb063a7765f58696))

* chore: test only one rendering method ([`5b22fa4`](https://github.com/edayot/model_resolver/commit/5b22fa4b5734ae7dbb05a105fb2d5f927814192b))

* chore: compression ([`309d68f`](https://github.com/edayot/model_resolver/commit/309d68f917b3f051e2fc4f1cb295dfd664c05878))

* chore: upload artifact ([`7f6fe62`](https://github.com/edayot/model_resolver/commit/7f6fe6289bbbc4d2d09f4ed7debedf1753f58e65))

* chore: setup mesa3d ([`5b012c0`](https://github.com/edayot/model_resolver/commit/5b012c079bc707c872d4fc5968aeea5997d9c7eb))

* chore: wip ([`4b9ade5`](https://github.com/edayot/model_resolver/commit/4b9ade5d1d8b708f482672f5dbb80bb384574735))

* chore: try update ([`729e0d6`](https://github.com/edayot/model_resolver/commit/729e0d67a2942eba63e4da44ec74974fc17b2e21))

* chore: add a windows test case ([`ffb454e`](https://github.com/edayot/model_resolver/commit/ffb454e82a80bd0ffe048c6c696c894b8a2396bb))

* chore: test case ([`679a62d`](https://github.com/edayot/model_resolver/commit/679a62d678434fbf3d0eebda8a2f9e4cd606d99f))

### Feature

* feat: shulker additionnal rotations ([`a9ff671`](https://github.com/edayot/model_resolver/commit/a9ff671764e04806e6a473a69cfab5322d2c01e6))

* feat: shulker box rendering #12 ([`3418552`](https://github.com/edayot/model_resolver/commit/3418552cea9702f2557256557e66245e67af5311))

* feat: add special `minecraft:conduit` #12 ([`4817521`](https://github.com/edayot/model_resolver/commit/4817521673ff5ab086b8f9e2ccb088745a20459e))

* feat: animation working + fix #11 ([`32a70b4`](https://github.com/edayot/model_resolver/commit/32a70b4b410faf99e42205d000673a2c05e61ae4))

* feat: move to a dedicated file #12 ([`36b88d5`](https://github.com/edayot/model_resolver/commit/36b88d53835ed633fed7c7c478437874ac809f46))

### Fix

* fix: random not so random for structures ([`db238c4`](https://github.com/edayot/model_resolver/commit/db238c451bed070cf16dea3e62f9b3499b893495))

### Unknown

* m ([`0f203db`](https://github.com/edayot/model_resolver/commit/0f203db0df57b514c4d4e966fa873b8695ab40d3))

* n ([`a431217`](https://github.com/edayot/model_resolver/commit/a431217e1e36e5c7b240a8094258e0e0835bfdb6))

* m ([`6d6b4e3`](https://github.com/edayot/model_resolver/commit/6d6b4e338e1950deee1ae69eeb5c3a519c67ed6b))

* l ([`b8a4c25`](https://github.com/edayot/model_resolver/commit/b8a4c25b206bb855eb284de1d02dda4eae65d3e3))

* k ([`d64861f`](https://github.com/edayot/model_resolver/commit/d64861f2ca0501af2c174a0fd87ff2dd5481c4cf))

* j ([`60e33fb`](https://github.com/edayot/model_resolver/commit/60e33fb1964b33f0224c6d745cc0480df55b52f9))

* i ([`2551dcc`](https://github.com/edayot/model_resolver/commit/2551dcc7309a983041617035c079584aaee1a1e1))

* h ([`a72a130`](https://github.com/edayot/model_resolver/commit/a72a13078074eb39d5714663a47316c2b31e0741))

* g ([`5f13716`](https://github.com/edayot/model_resolver/commit/5f1371680093c79522389e6e393a212ac083d5d5))

* f ([`c009292`](https://github.com/edayot/model_resolver/commit/c0092922089e952dac5f024e3d28a2fd140d6cb1))

* e ([`f0eca20`](https://github.com/edayot/model_resolver/commit/f0eca207e3690363d76b074f3a53be504e27ff91))

* d ([`248790d`](https://github.com/edayot/model_resolver/commit/248790d071b9f179f4432ec38e3e6bb1158dc11e))

* c ([`c6a923c`](https://github.com/edayot/model_resolver/commit/c6a923cee3bc1666f29dea7f369b6c35a48bd03f))

* b ([`4d0b316`](https://github.com/edayot/model_resolver/commit/4d0b316dba2e347828b4381949980838cd2086af))

* a ([`dc546c9`](https://github.com/edayot/model_resolver/commit/dc546c9a2cce7f887bc4b71e95de4ecae1a0f85a))

* x ([`cb01d6f`](https://github.com/edayot/model_resolver/commit/cb01d6f0ed36a7ef02f691b85f3374af82193059))

* q ([`e799ae6`](https://github.com/edayot/model_resolver/commit/e799ae64cc0a6398ac163c909516b5efbaf422a9))

* v ([`e01b800`](https://github.com/edayot/model_resolver/commit/e01b8006d4c7a46d83f10af5a26e04f26e86b3a9))

* u ([`7e1f26c`](https://github.com/edayot/model_resolver/commit/7e1f26c1ccad7e5bf06bfc4c5d0e0b0f06a95295))

* t ([`64112cc`](https://github.com/edayot/model_resolver/commit/64112cc9d2495b08c595424b9ec760628aa62295))

* r ([`33c3cab`](https://github.com/edayot/model_resolver/commit/33c3cab8c2e6377aaf6953f2fabe75a32f6837d5))

* q ([`c861721`](https://github.com/edayot/model_resolver/commit/c8617214b5ae8d9403b3a06d5d1907a56536b296))

* p ([`2087e2f`](https://github.com/edayot/model_resolver/commit/2087e2ff33572ea4165f289598245b3f8cfd0e04))

* o ([`adc5072`](https://github.com/edayot/model_resolver/commit/adc5072d76555b75c6ac7e7b77fc214a10770263))

* k ([`91c724f`](https://github.com/edayot/model_resolver/commit/91c724f722f35b91c4ab33af0d8c3a34c0f9eac0))


## v1.0.2 (2024-12-15)

### Fix

* fix: resolve_key ([`f56b7b5`](https://github.com/edayot/model_resolver/commit/f56b7b58da6c80b736235c5d1b8adf2454f1a20e))


## v1.0.1 (2024-12-15)

### Fix

* fix: latest ([`e7bf6b5`](https://github.com/edayot/model_resolver/commit/e7bf6b5143a2a7eb951a9fcbb9480844b90edce8))


## v1.0.0 (2024-12-15)

### Chore

* chore: major on zero ([`7eccca2`](https://github.com/edayot/model_resolver/commit/7eccca2bdaec6bfaaa5c511edc9e5c3290018853))

* chore: test build ([`7e8b8c8`](https://github.com/edayot/model_resolver/commit/7e8b8c8c57baa7c31fb930e92bb026ac44a5da84))

* chore: test are working ([`7f15c46`](https://github.com/edayot/model_resolver/commit/7f15c464300ec33ff5d840b3b1e543560422680f))

* chore: update python ([`c74a097`](https://github.com/edayot/model_resolver/commit/c74a0975d0911f06e3bc6795983a4aea3121509c))

* chore: test testing ([`24d8409`](https://github.com/edayot/model_resolver/commit/24d840935fdd96e585c3c58e356c297d4862bd0a))

* chore: update beet ([`2c18a87`](https://github.com/edayot/model_resolver/commit/2c18a87542c2dac28b82fc3f0553de9baea22a93))

* chore: update test case ([`70b31f4`](https://github.com/edayot/model_resolver/commit/70b31f4924b24aeca69c73dc1512c312ff674c23))

* chore: update pyopengl ([`6caf215`](https://github.com/edayot/model_resolver/commit/6caf215f986a9b490159773284cc3fd7efa4abd6))

* chore: format script ([`0625860`](https://github.com/edayot/model_resolver/commit/06258600558350f6bdb6b49da94c14ddf2984228))

### Feature

* feat: updated packgetter ([`d6717de`](https://github.com/edayot/model_resolver/commit/d6717de3f8389061f73746fc7c5a90dbaa13556e))

* feat: globalization of PackGetter ([`c3d1fd8`](https://github.com/edayot/model_resolver/commit/c3d1fd8586ad259d60118fffd04d0d4f941a516b))

* feat: structure rendering ([`71636c2`](https://github.com/edayot/model_resolver/commit/71636c2c35ff6571e98facd09fd251b31d39c83c))

* feat: render multipart working FINE ([`85b3c7a`](https://github.com/edayot/model_resolver/commit/85b3c7a075158742c76c36f2dfd6f7f8e99f10e2))

* feat: new test model ([`1fd05e2`](https://github.com/edayot/model_resolver/commit/1fd05e29854657d075396fbfc1bd27aaa5980489))

* feat: opts for disabling special rendering + render_size from Render object ([`91f3232`](https://github.com/edayot/model_resolver/commit/91f3232ec38ef0ea7b88ef11a78965cbe5baeaa1))

* feat: update to 1.21.4-pre1 ([`edbb984`](https://github.com/edayot/model_resolver/commit/edbb984c849fce719f4dab8356fa4514628f2e89))

* feat: 95% on heads ([`bccc63d`](https://github.com/edayot/model_resolver/commit/bccc63d13a7b88935bc0850d1411126519a912d8))

### Fix

* fix: center structure ([`225f411`](https://github.com/edayot/model_resolver/commit/225f4118ca9d61796a9d5a257563c10959fa687f))

* fix: structure render ([`1ce4b65`](https://github.com/edayot/model_resolver/commit/1ce4b65e75d25dffdf80f39d26dc5859979b4c03))

* fix: test case ([`acaeb96`](https://github.com/edayot/model_resolver/commit/acaeb960d429982793a8ee591ea596ec3c1fd68d))

* fix: tint_source now accept non prefixed minecraft: values ([`be52fc4`](https://github.com/edayot/model_resolver/commit/be52fc41a51b69e26787fcbf87521a5952b7ff35))

* fix: parsing ([`faa6ef3`](https://github.com/edayot/model_resolver/commit/faa6ef318a6348af53ee27a165c12859371a0d0f))

* fix: animation not always showing ([`20e3fa6`](https://github.com/edayot/model_resolver/commit/20e3fa61c735ed2d5fde546c7b34c383719c95c6))

### Refactor

* refactor: organize into different files ([`cacc159`](https://github.com/edayot/model_resolver/commit/cacc1592af5f967c9d16856c86e18d48c8407eea))

### Style

* style: remove unused import ([`469726f`](https://github.com/edayot/model_resolver/commit/469726f9fd1a0bf26160d1347ffef0cc26a1831d))

### Unknown

* biblop ([`b62cf89`](https://github.com/edayot/model_resolver/commit/b62cf89de8f2a4d166226e3fb244632dc9b17f12))

* ptdr ([`cfc13db`](https://github.com/edayot/model_resolver/commit/cfc13dba1e6c3691eb47c7bebfaaa4f547186be7))


## v0.16.1 (2024-11-16)

### Chore

* chore: retry ([`a6e5246`](https://github.com/edayot/model_resolver/commit/a6e5246dad098f2ae7add66ed4352347fd4cc9bf))


## v0.16.0 (2024-11-16)

### Chore

* chore: fix ci ([`4db27d1`](https://github.com/edayot/model_resolver/commit/4db27d1297d9541834c2608f4b5705d1c56979aa))

* chore: downgrade ([`5955286`](https://github.com/edayot/model_resolver/commit/59552860f7633342e17f92f3e8859afe508b383d))

* chore: add semantic release ([`aaa73e3`](https://github.com/edayot/model_resolver/commit/aaa73e3b560f5f2f12a1db0f3224ce45ca5715e7))

### Documentation

* docs: update readme ([`c40886e`](https://github.com/edayot/model_resolver/commit/c40886e9961a6764d30e2798d665812aac5886be))

### Feature

* feat: player head special ([`9756185`](https://github.com/edayot/model_resolver/commit/97561855997b73a9f186b636b4675f33e1edc954))

* feat: add special model handling ([`ce24497`](https://github.com/edayot/model_resolver/commit/ce244976da1464a60de807057568bf6e02b965c8))

* feat: separate default and user components ([`d74420b`](https://github.com/edayot/model_resolver/commit/d74420b87f044ddca7205906c5e049bc17b43fb9))

* feat: handling of animations ([`340dba6`](https://github.com/edayot/model_resolver/commit/340dba6340ff66eeefa386380e8ac356ac633432))

* feat: refactor + ModelRenderTask ([`046933d`](https://github.com/edayot/model_resolver/commit/046933de84967f8b1d24d0e72547e39f18a0a409))

* feat: new snapshot + all vanilla models working ([`5809aee`](https://github.com/edayot/model_resolver/commit/5809aee159775cba3f2ad652bc2d3446dbc9169c))

* feat: use_cache is working ([`6676c6d`](https://github.com/edayot/model_resolver/commit/6676c6d3517c2f4b4b9090d93e30a33d28bd8ffb))

* feat: add baking + atlas resolving ([`81dca00`](https://github.com/edayot/model_resolver/commit/81dca00525d62ec9cc6912f9fdb3fbe071c1663c))

* feat: new render protocol ([`ba41ea2`](https://github.com/edayot/model_resolver/commit/ba41ea29ba25dc31f0f692a8d809b92b6befcd22))

* feat: new test ([`8fca7cb`](https://github.com/edayot/model_resolver/commit/8fca7cb4a6a35f229af00bd5e7c896b92fc023ff))

* feat: item model parsing ([`de5f0ae`](https://github.com/edayot/model_resolver/commit/de5f0ae77bc963b3b28a96e1bba927ff16a15dd7))

### Fix

* fix: rename ([`f9c9da0`](https://github.com/edayot/model_resolver/commit/f9c9da09b4f52d2ca7f4c5e0a97aae470d4e74a9))

* fix: models not accesible ([`0cde0b4`](https://github.com/edayot/model_resolver/commit/0cde0b4fbcb28026031240966c6a5c24f1d3e585))

* fix: delete useless things ([`ae616f6`](https://github.com/edayot/model_resolver/commit/ae616f673bdae6ea70d9c6699b61ef107dcbbb90))

* fix: useless file delete ([`b9d522e`](https://github.com/edayot/model_resolver/commit/b9d522eb3faf2fef207d48c6d9e06087a4537643))

### Style

* style: black ([`6aa8824`](https://github.com/edayot/model_resolver/commit/6aa8824733b4ced3a48ea720610cf2ee8555778f))

### Unknown

* Merge pull request #9 from edayot/new_task_thing

New task thing ([`4a7448d`](https://github.com/edayot/model_resolver/commit/4a7448d15cd49b32a360ee5189f21005973f1604))

* new pipeliinne ([`9593d4e`](https://github.com/edayot/model_resolver/commit/9593d4e1dca2d0c716292c86947e86309eb6ed05))

* a ([`08bf444`](https://github.com/edayot/model_resolver/commit/08bf44413ded52fb554dac1d4a3f08339b9eeb52))

* wip ([`a36ebe6`](https://github.com/edayot/model_resolver/commit/a36ebe63ad558d5c9b3dcedd47e860ed23058028))

* wip ([`e8c0efe`](https://github.com/edayot/model_resolver/commit/e8c0efe592bd430354d939040c2858d8fbc14f99))


## v0.15.0 (2024-11-10)

### Fix

* fix: structure render by default ([`9cdd812`](https://github.com/edayot/model_resolver/commit/9cdd81202f605f4dc3283830e7048ec0ff5bfced))

### Unknown

* 0.15.0 ([`86cec55`](https://github.com/edayot/model_resolver/commit/86cec5552a1f78bdd48cbd50d2509e6ec46f8137))


## v0.14.1 (2024-11-07)

### Fix

* fix: texture missing ([`028c14d`](https://github.com/edayot/model_resolver/commit/028c14dfb25aee0891afacd07a623bc432056eec))

### Unknown

* 0.14.1 ([`0a90740`](https://github.com/edayot/model_resolver/commit/0a90740207710782c34ccbcc4cb817e8ccc478a4))


## v0.14.0 (2024-11-07)

### Feature

* feat: new opt ([`0198b07`](https://github.com/edayot/model_resolver/commit/0198b073dee171ed307e7a51d1724786a6f6867a))

### Unknown

* 0.14.0 ([`843e7dd`](https://github.com/edayot/model_resolver/commit/843e7ddd8ff235d8515e0123be6a7cd770910e31))


## v0.13.0 (2024-11-07)

### Feature

* feat: new test behaviour ([`01bea21`](https://github.com/edayot/model_resolver/commit/01bea21da1cf8dfeb1516b77aa7627af6b724277))

* feat: new disable print function ([`d075c0f`](https://github.com/edayot/model_resolver/commit/d075c0f1880d7dc706db3613879f7f92e8ddc140))

* feat: new example ([`fe92910`](https://github.com/edayot/model_resolver/commit/fe92910f9aac2a3be5484828cdd930ebac209f0b))

* feat: 3/2 ([`401ce64`](https://github.com/edayot/model_resolver/commit/401ce648f54a3cc59bffd3eb4ec78176b17de17e))

* feat: a logo ? ([`bfb2f92`](https://github.com/edayot/model_resolver/commit/bfb2f92bdd3982b6bd552938640385c2f839d160))

* feat: blockstate colorizing ([`8ff2025`](https://github.com/edayot/model_resolver/commit/8ff2025bfe8c51288e3919578120f54cd06999ec))

* feat: update test ([`9f218c0`](https://github.com/edayot/model_resolver/commit/9f218c0b9856ea76eeec154849fd63705181df47))

* feat: new blockstates for all chests ([`8cfe4ca`](https://github.com/edayot/model_resolver/commit/8cfe4ca2a711ab2ad09b2f76bf632f9af58c1af6))

* feat: wip static models ([`e89f302`](https://github.com/edayot/model_resolver/commit/e89f3021d7fd17a20eb205b5a78e0f350abf8528))

* feat: wip uvlock ([`abeaad2`](https://github.com/edayot/model_resolver/commit/abeaad26bf2d3bc0dc4332628b7c8b472bad50bd))

* feat: starting to be cool ([`52b3468`](https://github.com/edayot/model_resolver/commit/52b3468bd928a1e607f44ab7fa8ed2b802f8743c))

* feat: testing with different structures ([`c360328`](https://github.com/edayot/model_resolver/commit/c360328a32442a27615fb2e4c6615d051293ac6b))

* feat: possibility to add additional rotation ([`aea3686`](https://github.com/edayot/model_resolver/commit/aea3686b10cd2f6853640e49c797c34c049d62ca))

* feat: done when wondition ([`e4021e5`](https://github.com/edayot/model_resolver/commit/e4021e5412594fadf81cf11d0f488b40621eb203))

* feat: finding the good variant ([`31b8a0d`](https://github.com/edayot/model_resolver/commit/31b8a0d8d0e6dc36072a9671e0a8a39937361602))

* feat: structure render wip ([`805ff9a`](https://github.com/edayot/model_resolver/commit/805ff9ac3c1a37d80a7e69252caa0d561527459d))

* feat: using object render ([`676a7dc`](https://github.com/edayot/model_resolver/commit/676a7dce25a5c07e5640e516da0d958434cf5206))

* feat: new rendering system ([`a354259`](https://github.com/edayot/model_resolver/commit/a354259f97e90a2d60b8544de3ad939008642377))

### Fix

* fix: using the good minecraft version ([`3f7b3f1`](https://github.com/edayot/model_resolver/commit/3f7b3f16448112a8cb9094575ea20df86268d2d3))

* fix: wrong structure ([`b325e51`](https://github.com/edayot/model_resolver/commit/b325e51aa434b91f054883f9bccfd025830a2273))

* fix: unused variable + display option ([`45bfa6d`](https://github.com/edayot/model_resolver/commit/45bfa6da16fd99b484c01ee9b85584e01f9d9306))

* fix: not loading all vanilla models for rendering struct ([`0c74807`](https://github.com/edayot/model_resolver/commit/0c74807d6fbf08509e0edc1222ca0833437d3248))

### Unknown

* 0.13.0 ([`327b82c`](https://github.com/edayot/model_resolver/commit/327b82c61546e52b934efe75e3214aecde7dde77))


## v0.12.0 (2024-08-15)

### Chore

* chore: update beet version ([`f282e1d`](https://github.com/edayot/model_resolver/commit/f282e1d7875133f1b5b5a1dff6f6960e5b610879))

### Feature

* feat: new cli option ([`f0d989d`](https://github.com/edayot/model_resolver/commit/f0d989dc75c57735c1ded5754bfe3b3b7874ccfa))

### Unknown

* 0.12.0 ([`088e564`](https://github.com/edayot/model_resolver/commit/088e5649654817780f81c9312c92bfeb0933a8cd))

* move to examples ([`196562e`](https://github.com/edayot/model_resolver/commit/196562ef7ef01b04264728046e6e1b93ea09ab06))


## v0.11.1 (2024-08-06)

### Fix

* fix: some animations not rendered correctly ([`31b1851`](https://github.com/edayot/model_resolver/commit/31b185152ec5e629b43eb3890d33643f0b970987))

### Unknown

* 0.11.1 ([`62eb242`](https://github.com/edayot/model_resolver/commit/62eb24288ab00b351a9b18723f6f369bf3875287))


## v0.11.0 (2024-08-06)

### Chore

* chore: renames ([`84a241a`](https://github.com/edayot/model_resolver/commit/84a241aed80a3f3ec256040e5187b7c8f03b19a5))

* chore: run tests ([`46f3776`](https://github.com/edayot/model_resolver/commit/46f37769a19f85a6a34a5f7edaa33bea67b70b42))

* chore: all white test ([`1e6ec8e`](https://github.com/edayot/model_resolver/commit/1e6ec8eb98b25b9e34bb20aefdebaf8274c74211))

### Feature

* feat: tests load_vanilla ([`bca913f`](https://github.com/edayot/model_resolver/commit/bca913f8aa67aa84dcd8fe4f72d2c52fa70d112e))

### Fix

* fix: cactus and redstone torch ([`202eb52`](https://github.com/edayot/model_resolver/commit/202eb52c415da5d9225b2326b0e63a271b8d4ba9))

* fix: cake + redstone torch ([`7c6584c`](https://github.com/edayot/model_resolver/commit/7c6584c5a92b8d0c01c88f168dc91438e86e5cf1))

* fix: cleanup ([`af922e2`](https://github.com/edayot/model_resolver/commit/af922e2b780c02699a22ae6acd71d8044a51f1e7))

### Style

* style: black ([`3945131`](https://github.com/edayot/model_resolver/commit/39451311bd67486dd8686d146a8f1c20361cbb2e))

### Unknown

* 0.11.0 ([`beb1618`](https://github.com/edayot/model_resolver/commit/beb1618b7051d8f47bd91d4d7033881de79fa7e7))

* disable ([`3fa3489`](https://github.com/edayot/model_resolver/commit/3fa3489904f6a3180ca41733f2e963882c059a2b))

* fd ([`70799c2`](https://github.com/edayot/model_resolver/commit/70799c219bf823a29512c0e44aa920c59cfe47e2))

* sqdd ([`00d7102`](https://github.com/edayot/model_resolver/commit/00d71023e2c9808cceae599da817a38e6374dd90))

* sqdsd ([`22c2011`](https://github.com/edayot/model_resolver/commit/22c201140e358ef799e29b304817df9672537b11))

* try ([`6eb94d5`](https://github.com/edayot/model_resolver/commit/6eb94d5d5008fca9060c5e328a3791c17f281001))

* restore modif ([`feaef6c`](https://github.com/edayot/model_resolver/commit/feaef6cb37c6d83fe6d5b414ea73f5e4b6d535cd))

* test bad modification ([`2a3a6f9`](https://github.com/edayot/model_resolver/commit/2a3a6f985fe4909c82404e324977ed58ca6b6c59))

* Update snapshots for a127ba5cc37401ed4840f7eeefb634d78a2f1780 ([`2c27542`](https://github.com/edayot/model_resolver/commit/2c2754239a69643884cde901f5688e774aacf45b))

* ff ([`a127ba5`](https://github.com/edayot/model_resolver/commit/a127ba5cc37401ed4840f7eeefb634d78a2f1780))

* test ([`c400167`](https://github.com/edayot/model_resolver/commit/c4001673c012f2cff13279c83057baea1bc4e69d))

* good typing ([`43078c5`](https://github.com/edayot/model_resolver/commit/43078c574809347a0416ee94a9ad6ee3891faf85))


## v0.10.0 (2024-07-17)

### Fix

* fix: upgrade pyopengl +rename variables ([`076a608`](https://github.com/edayot/model_resolver/commit/076a608730ade8a2defe2f425565c86658702f5d))

### Unknown

* 0.10.0 ([`60ad648`](https://github.com/edayot/model_resolver/commit/60ad64894f6b5fb9705a305d38d07d9e7e0d0345))


## v0.9.0 (2024-06-13)

### Chore

* chore: artifact every commit ([`e0795d2`](https://github.com/edayot/model_resolver/commit/e0795d28626d9932987c43ecd80b8f1a9167793d))

* chore: downgrade pyopengl version ([`c77106f`](https://github.com/edayot/model_resolver/commit/c77106f6ad4f91e13bd55b95ae6c4451209a648d))

### Feature

* feat: a good typing ([`96bdd2e`](https://github.com/edayot/model_resolver/commit/96bdd2e1cd962cd7a3d9dbc29778f87a99e08b4c))

### Unknown

* 0.9.0 ([`877f4db`](https://github.com/edayot/model_resolver/commit/877f4db95bcce14e6b383089f097fe42e6a51602))


## v0.8.4 (2024-05-30)

### Unknown

* 0.8.4 ([`8cd99a3`](https://github.com/edayot/model_resolver/commit/8cd99a36e5d115c3a0704344d643e0d868a79eca))


## v0.8.3 (2024-05-30)

### Fix

* fix: speed ([`c0820d8`](https://github.com/edayot/model_resolver/commit/c0820d85ebb355e8c25dc673e13a2370c17d9cb1))

* fix: merged is not always there ([`0372da6`](https://github.com/edayot/model_resolver/commit/0372da63df20eb5cf05805eeda09aa1d80189cd5))

### Unknown

* 0.8.3 ([`a5fa1b1`](https://github.com/edayot/model_resolver/commit/a5fa1b1089d60505fc87706db3682e3f16bcaee1))


## v0.8.2 (2024-05-29)

### Fix

* fix: really adding to ctx ([`aadddb0`](https://github.com/edayot/model_resolver/commit/aadddb09c62e408b160f620653b10906829790a2))

### Unknown

* 0.8.2 ([`aa4e060`](https://github.com/edayot/model_resolver/commit/aa4e06066437f0c1e38752d45618ccc29a2c476d))


## v0.8.1 (2024-05-29)

### Fix

* fix: special filter overwrite filter ([`3f593f6`](https://github.com/edayot/model_resolver/commit/3f593f68a4072ff8b1a58b79814fd943c4991dbc))

### Unknown

* 0.8.1 ([`e9c8227`](https://github.com/edayot/model_resolver/commit/e9c82276b098b9f4b933caff57f1986ea63a148a))


## v0.8.0 (2024-05-29)

### Feature

* feat: add a minimize case to have better lightning ([`40bc65b`](https://github.com/edayot/model_resolver/commit/40bc65b4b6da7441c180c4ffe97458ca7d46a5b3))

* feat: configurable light position ([`e23778b`](https://github.com/edayot/model_resolver/commit/e23778be02a722c4240e4a2c3ff8587691b43c89))

### Fix

* fix: cli require some args ([`43ba058`](https://github.com/edayot/model_resolver/commit/43ba058a9e740f4808870ec660825bcd4af49d08))

### Unknown

* 0.8.0 ([`6c56692`](https://github.com/edayot/model_resolver/commit/6c56692ed6dcdae9a1d34f0902148fb5cfa8ffb9))


## v0.7.0 (2024-05-25)

### Feature

* feat: option to specify the namespace where renders are in ([`e1ace8e`](https://github.com/edayot/model_resolver/commit/e1ace8e06a4094b93dcf2c8621ada342dcbfa0c0))

* feat: adding match key to filters ([`de0d2ec`](https://github.com/edayot/model_resolver/commit/de0d2ec95eab61ee8a8ada372ff99fd1e09d99cf))

### Unknown

* 0.7.0 ([`76d22e6`](https://github.com/edayot/model_resolver/commit/76d22e6d3368a84ebd5c672c6fc2e639a4c9b093))


## v0.6.3 (2024-05-25)

### Unknown

* 0.6.3 ([`e759fe4`](https://github.com/edayot/model_resolver/commit/e759fe41d597d8ea79921f2fabfbe2cd89fcf905))

* fix:strings args are optional ([`ea10102`](https://github.com/edayot/model_resolver/commit/ea1010270995d3060cbe707c9adea15850dffa20))


## v0.6.2 (2024-05-24)

### Feature

* feat: add a the __special_filter__ option to add a more finite control over image storing location ([`cf8e51f`](https://github.com/edayot/model_resolver/commit/cf8e51f05b1526eec5589e1f93d8478efd1ccd9c))

### Unknown

* 0.6.2 ([`ea8cb0c`](https://github.com/edayot/model_resolver/commit/ea8cb0c7c7c5bbc04aeea6415118089629032882))


## v0.6.1 (2024-05-24)

### Fix

* fix: parent from ctx are now recognized ([`92deaaa`](https://github.com/edayot/model_resolver/commit/92deaaadf49d79680fc31a3037e9d96c86493732))

### Unknown

* 0.6.1 ([`3fb660e`](https://github.com/edayot/model_resolver/commit/3fb660e5fd54621499793453070e57b02af30340))


## v0.6.0 (2024-05-24)

### Feature

* feat: filter on all models ([`27dee48`](https://github.com/edayot/model_resolver/commit/27dee48632a54d1b7687422a16d61aad32700b54))

### Unknown

* 0.6.0 ([`b14a990`](https://github.com/edayot/model_resolver/commit/b14a9906940e9b7ddf76226835216395000c1bbd))


## v0.5.0 (2024-05-23)

### Chore

* chore: log level info ([`dccce04`](https://github.com/edayot/model_resolver/commit/dccce04f42ab1900d434c51a9925d6d86c08ffb2))

* chore: adding more debug ([`060f548`](https://github.com/edayot/model_resolver/commit/060f5483f39b69573dde653b8c919a795c7778c6))

* chore: ptdr ([`e3708a4`](https://github.com/edayot/model_resolver/commit/e3708a4c7cd97a4b696ef79fbcdb54b49c574cb2))

* chore: test self hosted ([`304c3d1`](https://github.com/edayot/model_resolver/commit/304c3d1e670b1cf74ed25b6ae67ab1a397758bf5))

### Feature

* feat: implementing filtering ([`6039018`](https://github.com/edayot/model_resolver/commit/6039018c3b59df4ac34d1a0df3a021adce730706))

* feat: improve logging ([`c744631`](https://github.com/edayot/model_resolver/commit/c744631a271cfb5d070f4526ed4035c648a6123d))

### Fix

* fix: len &gt;0 to activate ([`1204d9e`](https://github.com/edayot/model_resolver/commit/1204d9e65126e4eb2d03c19bf3db0514d1f11ff1))

* fix: default is None ([`5ebd5ae`](https://github.com/edayot/model_resolver/commit/5ebd5ae8213f2ff71b83fbc49eaaacf17ec70f50))

### Unknown

* 0.5.0 ([`316d28d`](https://github.com/edayot/model_resolver/commit/316d28d8de44171250af49dcdf851d1c83e77cb2))


## v0.4.0 (2024-05-13)

### Chore

* chore: disable ([`5f8462d`](https://github.com/edayot/model_resolver/commit/5f8462df0bb347a35eedd6dbdf60da428a78f940))

### Feature

* feat: rescale working ([`a71743c`](https://github.com/edayot/model_resolver/commit/a71743cfd7649e0ea670e76d89c4d6f8b2a00db9))

* feat: deactivate workflows ([`37853d6`](https://github.com/edayot/model_resolver/commit/37853d674fc0ddcc525defb950d38b68a98dea2e))

* feat: new baking process, taking account gui_light ([`4fd0f9f`](https://github.com/edayot/model_resolver/commit/4fd0f9f11ecce78e250266524f78b0a2a5efa322))

* feat: supporting shade &amp; fix rotation origin ([`871e598`](https://github.com/edayot/model_resolver/commit/871e598f1c1608943695ee22d3ed5c046956969d))

* feat: added test campire (wip) + cull face / blend func ([`f9fef49`](https://github.com/edayot/model_resolver/commit/f9fef49889ec652a2ac35b0929adbec08a870d55))

### Unknown

* 0.4.0 ([`9b3ac68`](https://github.com/edayot/model_resolver/commit/9b3ac68787b8cac5b1329ee11cd92c84b38997e8))


## v0.3.0 (2024-05-13)

### Documentation

* docs: update readme ([`d8dd9ff`](https://github.com/edayot/model_resolver/commit/d8dd9ff9c30b811575caadcd7cd66a49176bdc82))

* docs: update readme ([`e3c4ee4`](https://github.com/edayot/model_resolver/commit/e3c4ee48a9fefc51d7b87e30122054e8d1cce01a))

### Feature

* feat: more tweaking ([`b4c7181`](https://github.com/edayot/model_resolver/commit/b4c71816955eaef2d6481be5cd7a934c0f7308d9))

* feat: more test/ better lightning ([`b0811b5`](https://github.com/edayot/model_resolver/commit/b0811b541d4204f6024db0b87f707c082e443612))

### Fix

* fix: more tweaks to lightning ([`5be2233`](https://github.com/edayot/model_resolver/commit/5be22332bd1699bbd9e0cc5ece7a4e50a1e28cfa))

### Unknown

* 0.3.0 ([`b294ee4`](https://github.com/edayot/model_resolver/commit/b294ee43ec01aa3021f955169130016bb1e12b2f))


## v0.2.0 (2024-05-12)

### Chore

* chore: del unused package ([`f41cff8`](https://github.com/edayot/model_resolver/commit/f41cff8264234afb051eb9971929d5e3a6a40910))

* chore: artifact ([`119ea29`](https://github.com/edayot/model_resolver/commit/119ea299834ee526804f78d309bbb4dda299c3be))

* chore: building ([`73e68c9`](https://github.com/edayot/model_resolver/commit/73e68c9c57fc3c9a550a6a4d6666ffe33af9e217))

* chore: try ([`ebc430f`](https://github.com/edayot/model_resolver/commit/ebc430f0ca5d3fd4374b29c3413bf76225250c11))

### Documentation

* docs: update readme.md ([`aab4308`](https://github.com/edayot/model_resolver/commit/aab4308f82c49f79380be0748423d2ab8eb660f6))

* docs: more readme usage ([`898992f`](https://github.com/edayot/model_resolver/commit/898992f28200b1e021de6629f33b3b31a2bcf542))

### Feature

* feat: add license + release action ([`dd3e538`](https://github.com/edayot/model_resolver/commit/dd3e538362b2c6e9797d6258961149d4b52a236d))

* feat: update CI script ([`0538d6d`](https://github.com/edayot/model_resolver/commit/0538d6d6a2bfef61fbab9c7a6b00157ba7d7180e))

* feat: cache invalidation +minecraft_version param ([`cdc9fad`](https://github.com/edayot/model_resolver/commit/cdc9fadfb6dd9df814f7b15056fe6bb5e178cc5c))

* feat: add __main__ ([`6e96e32`](https://github.com/edayot/model_resolver/commit/6e96e32cda4d945327f1f758490c4bab420b2127))

* feat: default naming for RP ([`63ef9d2`](https://github.com/edayot/model_resolver/commit/63ef9d271d279d96a218c4c3f55294996acd8da5))

* feat: CLI ([`7dff4d7`](https://github.com/edayot/model_resolver/commit/7dff4d7364f0356b92493e0031378ce01621ac61))

* feat: add block rendering (some one are bugged) ([`373f462`](https://github.com/edayot/model_resolver/commit/373f4628d55f1d813dd9cc4118f0db3940837afb))

* feat: enable render_size param ([`f4da76a`](https://github.com/edayot/model_resolver/commit/f4da76a7c7343f0dbd5e6acd268aa06b1089cfea))

* feat: test windows compatibility ([`ab5e685`](https://github.com/edayot/model_resolver/commit/ab5e6858cb28c329c926799b27501071f77c9325))

* feat: Animated textures ([`48752df`](https://github.com/edayot/model_resolver/commit/48752dfa2ec7890a7c901ea540c9cf82f66124fa))

* feat: wip lightning ([`025eb14`](https://github.com/edayot/model_resolver/commit/025eb14a81c8c81d0b671b361d76a25f8010fea0))

* feat: add hardocoded lightning ([`108c373`](https://github.com/edayot/model_resolver/commit/108c373d6344144b0a92744744159df5272cfd28))

* feat: adding caching ([`f45e714`](https://github.com/edayot/model_resolver/commit/f45e71471bf56582709f05ab0d910bd297bfdac2))

* feat: load vanilla as an option ([`6a96f08`](https://github.com/edayot/model_resolver/commit/6a96f080ec033b9a39f982916eb521f0c7fb3211))

* feat: atlas resolver + a plugin to render every vanilla items ([`62a75f6`](https://github.com/edayot/model_resolver/commit/62a75f6333d8a695f9f828ddd34749b7ab3d4fcc))

* feat: ROTATION WORKING ([`1e0cccf`](https://github.com/edayot/model_resolver/commit/1e0cccf8ff0db29be2906db80a3dd46f2a60dd00))

* feat: reorganizing, beet watch working ([`ccc45c2`](https://github.com/edayot/model_resolver/commit/ccc45c29d895d61a1b65dce9b6623c6e05398378))

* feat: interactive debug mode ([`1204849`](https://github.com/edayot/model_resolver/commit/12048496cbdcc95c1bbfeef4e8e64e95601d0c56))

* feat: transparency ([`98f5ac1`](https://github.com/edayot/model_resolver/commit/98f5ac1e5eeba188e79ea1ce828a5a67a42d2b60))

* feat: more test_case ([`d32d5bc`](https://github.com/edayot/model_resolver/commit/d32d5bc24af1a7482e14d4734859a3c864018d37))

### Fix

* fix: the branch is master ([`c5b2bab`](https://github.com/edayot/model_resolver/commit/c5b2bab2db4e55af1de561a5027b6bd5acbfc214))

* fix: use a working fork of pyopengl (my fork) ([`e5f82f2`](https://github.com/edayot/model_resolver/commit/e5f82f246c5e7b04de8b372e60c58c1bd13a0c03))

* fix: try ([`4eb11f6`](https://github.com/edayot/model_resolver/commit/4eb11f674b715a376278c559dd02fb7e0660aa59))

* fix: ordering ([`01906f3`](https://github.com/edayot/model_resolver/commit/01906f345b396d759cf01edad6aab8ff2c97d51e))

* fix: baking item models to render them the same way as block ([`5d18a5d`](https://github.com/edayot/model_resolver/commit/5d18a5d198daa8fe4c027f250e8cc5d51265edd8))

* fix: working behaviour ([`1550802`](https://github.com/edayot/model_resolver/commit/1550802c9c264a24ab056642f141b6debb7e697e))

* fix: key error ([`07b60a0`](https://github.com/edayot/model_resolver/commit/07b60a07ce221053f50cc161bc34a736bbfd76f8))

* fix: warning issue ([`754c11d`](https://github.com/edayot/model_resolver/commit/754c11d8029eabb7cf62bda9b8971f3a1ad0d15a))

* fix: rotation of the uv working ([`6363bf4`](https://github.com/edayot/model_resolver/commit/6363bf412f88054f6e095f84cc28e9d8679c18a6))

* fix: working CI ([`9633295`](https://github.com/edayot/model_resolver/commit/9633295784e644e26e8fecf1e563a4645766a1f8))

* fix: last uv change ([`98e2a01`](https://github.com/edayot/model_resolver/commit/98e2a0100c982a0460d08d34d8ec224a5ea32f92))

* fix: uv ordering ([`3f4ad5a`](https://github.com/edayot/model_resolver/commit/3f4ad5a1a678fbefd7c8449248f40c59f480f23f))

* fix: debug textures ([`10bffb1`](https://github.com/edayot/model_resolver/commit/10bffb15f976db0a77d8e47164baa3ce416e3b48))

* fix: uv rotation ([`22dcf1a`](https://github.com/edayot/model_resolver/commit/22dcf1ac1271308fbe2da062a0a9f54490618563))

### Style

* style: black ([`2f38de9`](https://github.com/edayot/model_resolver/commit/2f38de974d74315f2b36d4062cbeedbbc5073840))

* style: cleanup code ([`bd76fa4`](https://github.com/edayot/model_resolver/commit/bd76fa411e8faf21c0db959c46f2f2cc5259c5d4))

* style: black ([`640288c`](https://github.com/edayot/model_resolver/commit/640288c4c66ef678f38cf1d4e483d0c7d71ee509))

### Unknown

* 0.2.0 ([`f644e81`](https://github.com/edayot/model_resolver/commit/f644e81df436f5fd0e1578013f88208b4b9ce84f))

* Merge pull request #1 from edayot/test-windows-compatibility

Full windows compatibilty ([`f0aa0f5`](https://github.com/edayot/model_resolver/commit/f0aa0f5e6cd4f577355d26deec36ba97aee5f19d))

* Merge branch &#39;master&#39; into test-windows-compatibility ([`a99a8c3`](https://github.com/edayot/model_resolver/commit/a99a8c387c119c49ded3c117471ba066d0bd29e8))

* sfd ([`52b9494`](https://github.com/edayot/model_resolver/commit/52b9494fb4df2347ac6c93a12e3aea14518478a7))

* more debug ([`6ee1c3d`](https://github.com/edayot/model_resolver/commit/6ee1c3dae1c1fed538a7b201cb97257e10e2be8a))

* working with general items ([`33e5656`](https://github.com/edayot/model_resolver/commit/33e5656ec7589f15365a37eadd5e8568abbd452c))

* qsdsdq ([`791718b`](https://github.com/edayot/model_resolver/commit/791718b653de7c448ff7675db37a59d91ecffd74))

* dsd ([`3b06680`](https://github.com/edayot/model_resolver/commit/3b06680b02ddbf1d72563080a1300fa75168b937))

* woosh ([`3a2a6e4`](https://github.com/edayot/model_resolver/commit/3a2a6e4b0b90da668ff6b898cc212afbafe35d8a))

* wooosh ([`f1485e0`](https://github.com/edayot/model_resolver/commit/f1485e02045fe4fc4241ae191fe4078b5d1b26bc))

* wip ([`59e846f`](https://github.com/edayot/model_resolver/commit/59e846f61a60b02cb242368bf254034d38290e4a))

* wip ([`b77dfc6`](https://github.com/edayot/model_resolver/commit/b77dfc60143414aea07136f33cabaefbf3282ce4))

* render all ([`b266a99`](https://github.com/edayot/model_resolver/commit/b266a99e62c6febb3e06665ac00a34d8b0a26615))

* wip ([`90241d5`](https://github.com/edayot/model_resolver/commit/90241d5eb0a900ed83e5b95fa0e7f5c3c920e709))

* basic shading ([`e9d44be`](https://github.com/edayot/model_resolver/commit/e9d44beb41282ef8666ece1660092e7d47f36924))

* adjust values ([`5aee705`](https://github.com/edayot/model_resolver/commit/5aee70581966245401001123a9db850a1c683432))

* working renderer ([`56014f9`](https://github.com/edayot/model_resolver/commit/56014f9512f7106a21bd951a41b772240f21f529))

* test ([`85c1b2c`](https://github.com/edayot/model_resolver/commit/85c1b2c22bcf76cf52dcae8d958b0ab9c2c48e2f))
