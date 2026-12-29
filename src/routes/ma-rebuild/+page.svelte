<script lang="ts">
	import { base } from '$app/paths';
	import { installerUrl, pages, site, vccAddRepoUrl } from '$lib/site';
	import Contact from '$lib/Contact.svelte';
	import Link from '$lib/Link.svelte';
	import Seo from '$lib/Seo.svelte';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();

	const page = pages.find((p) => p.path === '/ma-rebuild/')!;
	const pkg = site.packages.find((p) => p.id === 'jp.illusive-isc.reframe-ma-rebuild')!;
	const installer = $derived(data.installers[pkg.id]);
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
<ul>
	<li>パラメーターの使用量が 156 から 138 に減ります (何も外さないとき)。部品を外すと、さらに減ります。</li>
	<li>ジュースを出したときに、左手が持つ形になります。</li>
	<li>立ちとしゃがみの Mirror を両方オンにしてしゃがんだあと、立ち姿勢に戻れます。</li>
</ul>

<h2>1. 入れる</h2>
<ol class="steps">
	<li>VCC で作ったアバタープロジェクトに、りりかの unitypackage を入れます。</li>
	<li>
		下のファイルを保存し、プロジェクトを Unity で開いた状態で取り込みます。最新版の導入が終わるまで待ちます。
	</li>
</ol>

{#if installer}
	<p>
		<Link class="button" href={installerUrl(installer.file)} download>ダウンロード ({installer.version})</Link>
	</p>
{:else}
	<p>準備中です。</p>
{/if}

<p>
	VCC から入れる場合は、<Link href={vccAddRepoUrl}>VCC に一覧を追加</Link>してから、Manage Packages で
	<strong>{pkg.name}</strong> を追加します。どちらの方法でも、Modular Avatar と NDMF が一緒に入ります。VRChat SDK は Avatars 3.10.6 以上が必要です。
</p>

<h2>2. 組み直す</h2>
<ol class="steps">
	<li>Unity を開くと、アバターを選ぶウィンドウが出ます。</li>
	<li>利用規約と特記事項を読み、守れる方は、作るアバターにチェックを入れて「作る」を押します。</li>
	<li>元のプレハブの隣に <code>ririka MA Rebuild</code> ができます。これをシーンに置いて使います。</li>
</ol>

<img src="{base}/images/ma-rebuild-window.png" width="520" height="350" alt="アバターを選ぶウィンドウ。りりかにチェックが入り、「選んだ 1 体を作る」のボタンが出ている" />

<p>
	ウィンドウは <strong>Tools → ReFrame MA Rebuild → アバターを選んで作る・作り直す</strong> からいつでも開けます。
</p>

<h2>3. 使わない部品を外す</h2>
<ol class="steps">
	<li>組み直したプレハブの中の一番上にある <strong>「部品を選んで外す」</strong> を選びます。</li>
	<li>Inspector の一覧で、使わない部品のチェックを外します。部品ごとに、減るパラメーターの使用量が出ます。</li>
	<li>いつもどおりアップロードします。外した部品はビルドのときに消えます。</li>
</ol>
<p>
	「全部元に戻す」でいつでも戻せます。姿勢・エモート・手の形は 1 つずつ外せて、Inspector の「▶ 再生」で動きを確かめられます。
</p>

<h2>気をつけること</h2>
<div class="note">
	<ul>
		<li>作成済みのアバターを「全部作り直す」と、組み直したプレハブと部品に加えた変更は消えます。変更を残したいときは「アニメーションだけ」を選びます。</li>
		<li>同じアバターに上書きでアップロードすると、保存されていた姿勢の番号がずれることがあります。姿勢を選び直してください。</li>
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
