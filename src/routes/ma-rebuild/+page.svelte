<script lang="ts">
	import { base } from '$app/paths';
	import { pages, site, vccAddRepoUrl } from '$lib/site';
	import Contact from '$lib/Contact.svelte';
	import Link from '$lib/Link.svelte';
	import Seo from '$lib/Seo.svelte';

	const page = pages.find((p) => p.path === '/ma-rebuild/')!;
	const pkg = site.packages.find((p) => p.id === 'jp.illusive-isc.reframe-ma-rebuild')!;
	// アバター用の unitypackage (アバターの設定 + ツール本体のインストーラー)。パッケージ側の .tools/build_avatar_package.py で作り、static/avatar-packages/ に置く。
	const avatarPackages = [{ label: 'りりか用', file: 'ReFrame_MARebuild_ririka_1.1.0.unitypackage', version: '1.1.0' }];
</script>

<Seo title={page.title} description={page.description} path={page.path} />

<h1>ReFrame MA Rebuild</h1>
<p class="lead">IKUSIA のアバターを、使わない部品を外せる形に組み直す</p>

<p>
	服・髪・小物・ギミック・エモートを、Prefab Variant と Modular Avatar の部品に分けて組み直します。使わない部品を外すと、メニュー・アニメーション・物・パラメーターがまとめて消えます。元のプレハブは書き換えません。
</p>

<div class="card">
	<h3>対応アバター</h3>
	<ul>
		<li><Link href="https://booth.pm/ja/items/6373683">りりか</Link> (v1.0.9 で確認しています)</li>
	</ul>
	<p class="small">ほかの IKUSIA のアバターも、順に追加する予定です。アバター本体は入っていないので、アバターを持っている方だけが使えます。</p>
</div>

<h2>元のりりかとの違い</h2>
<p>パラメーターの使用量が 156 から 138 に減ります (何も外さないとき)。部品を外すと、さらに減ります。</p>

<h2>1. 入れる</h2>
<ol class="steps">
	<li>VCC で作ったアバタープロジェクトに、りりかの unitypackage を入れます。</li>
	<li>
		下のアバター用のファイルを保存し、プロジェクトを Unity で開いた状態で取り込みます。アバターの設定と、組み直しツールの本体が入ります。導入が終わるまで待ちます。
	</li>
</ol>

<p>
	{#each avatarPackages as a (a.file)}
		<Link class="button" href="{base}/avatar-packages/{a.file}" download>{a.label}をダウンロード ({a.version})</Link>
	{/each}
</p>

<p>
	2 体目からも同じです。そのアバター用のファイルを取り込むと、アバターの設定だけが足されます。ツールの本体は、入っていないか古いときだけ入ります。Modular Avatar と NDMF も一緒に入ります。VRChat SDK は Avatars 3.10.6 以上が必要です。
</p>
<p class="small">
	ツールの本体だけなら、VCC からも入れられます (<Link href={vccAddRepoUrl}>VCC に一覧を追加</Link>してから、Manage Packages で <strong>{pkg.name}</strong> を追加)。その場合も、アバターの設定は上のファイルで入れてください。導入には anatawa12 さんの VPMPackageAutoInstaller を使っています。
</p>

<h2>2. ウィンドウを開く</h2>
<ol class="steps">
	<li>導入が終わると、Unity にアバターを選ぶウィンドウが出ます。</li>
	<li>出ないときは、上のメニューの <strong>Tools → ReFrame MA Rebuild → アバターを選んで作る・作り直す</strong> から開けます。あとからも、いつでも開けます。</li>
</ol>

<h2>3. りりかを選んで作る</h2>
<ol class="steps">
	<li>りりかの左のチェックを入れます。</li>
	<li>利用規約と特記事項を守れる方は、「選んだ 1 体を作る」を押します。</li>
	<li>元のプレハブの隣に <code>ririka MA Rebuild</code> ができます。これをシーンに置いて使います。元の <code>ririka</code> はそのままです。</li>
</ol>

<img src="{base}/images/ma-rebuild-window.png" width="520" height="350" alt="アバターを選ぶウィンドウ。りりかにチェックが入り、「選んだ 1 体を作る」のボタンが出ている" />

<h2>4. 使わない部品を外す</h2>
<ol class="steps">
	<li>シーンに置いた <code>ririka MA Rebuild</code> の左の ▶ を押して開きます。</li>
	<li>
		使わない部品を外します。どちらの方法でも外せます。
		<ul>
			<li>
				<strong>ツールで外す</strong>: 中にある <strong>「部品を選んで外す」</strong> (<code>Playable Layers</code> のすぐ上) を選び、Inspector の一覧で、使わない部品のチェックを外します。入れ直せば戻ります。部品ごとに、減るパラメーターの使用量が出ます。
			</li>
			<li>
				<strong>手で外す</strong>: Hierarchy で、使わない部品を選んで消します。<code>closet</code> の中の <code>Hair</code> など、部品ごと消せます。
			</li>
		</ul>
	</li>
	<li>あとは、いつも通り改変してアップロードします。外した部品は、アップロードのときに消えます。</li>
</ol>
<p>
	ツールで外した部品は、「全部元に戻す」でまとめて戻せます。姿勢・エモート・手の形は 1 つずつ外せて、Inspector の「▶ 再生」で動きを確かめられます。
</p>

<h2>作り直したいとき</h2>
<ol class="steps">
	<li>上のメニューの <strong>Tools → ReFrame MA Rebuild → アバターを選んで作る・作り直す</strong> を選びます。</li>
	<li>
		りりかにチェックを入れて、どちらかを選びます。
		<ul>
			<li><strong>全部作り直す</strong>: プレハブと部品に加えた変更は消えます。</li>
			<li><strong>アニメーションだけ</strong>: プレハブと部品に加えた変更は残ります。</li>
		</ul>
	</li>
	<li>下の「選んだ 1 体を作り直す」を押します。</li>
</ol>
<p>りりか本体やツールを更新したあとは、「アニメーションだけ」で足ります。</p>

<h2>気をつけること</h2>
<div class="note">
	<ul>
		<li>作成済みのアバターを「全部作り直す」と、組み直したプレハブと部品に加えた変更は消えます。変更を残したいときは「アニメーションだけ」を選びます。</li>
		<li>同じアバターに上書きでアップロードすると、前と違う姿勢になることがあります。姿勢を選び直せば直ります。</li>
		<li>組み直したプレハブとアニメーションにも、元のアバターの利用規約が適用されます。</li>
	</ul>
</div>

<p>
	<Link href="https://github.com/{pkg.repo}">GitHub</Link> /
	<Link href="{base}/changelog/">更新履歴</Link> /
	<Link href="{base}/packages/">配布 zip の一覧</Link>
</p>

<Contact />

<style>
	img {
		display: block;
		max-width: 100%;
		height: auto;
		margin: 1rem 0;
		border-radius: 10px;
	}
</style>
