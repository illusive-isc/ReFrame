<script lang="ts">
	import { base } from '$app/paths';
	import { installerUrl, pages, site, vccAddRepoUrl } from '$lib/site';
	import Contact from '$lib/Contact.svelte';
	import Link from '$lib/Link.svelte';
	import Seo from '$lib/Seo.svelte';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();

	const page = pages.find((p) => p.path === '/install/')!;

	// 配るのはアバター用だけ。共通部分は依存として一緒に入る。
	// ここは「どちらを落とせばよいか」だけ分かればよいので、説明は短くする
	// (パッケージの中身の説明は /packages/ にある)。
	const blurbs: Record<string, string> = {
		'jp.illusive-isc.reframe-kaguya': '輝夜用のパッケージです。',
		'jp.illusive-isc.reframe-rurune': 'ルルネ用のパッケージです。',
		'jp.illusive-isc.reframe-chiyu': 'ちゆ (plium) 用のパッケージです。'
	};
	const avatars = $derived(
		site.packages
			.filter((p) => 'avatar' in p && p.id !== 'jp.illusive-isc.reframe-ma-rebuild')
			.map((p) => ({ ...p, blurb: blurbs[p.id] ?? p.summary, installer: data.installers[p.id] }))
	);
	const core = $derived(data.installers['jp.illusive-isc.reframe-core']);
</script>

<Seo title={page.title} description={page.description} path={page.path} />

<h1>導入と更新</h1>
<p class="lead">
	UnityPackage を利用して VCC へ登録します。使うアバターのファイルを Unity
	に取り込むと、一覧の登録とパッケージの追加が自動で行われます。更新のときも同じ手順です。
</p>

<h2>手順</h2>

<ol class="steps">
	<li>下から、使うアバターのファイルを保存します。</li>
	<li>
		対象のプロジェクトを Unity で開いた状態で、保存したファイルをダブルクリックするか、Unity
		の画面にドラッグします。
	</li>
	<li>取り込みの確認が出たら、そのまま進めます。最新版の導入が終わるまで待ちます。</li>
</ol>

<div class="grid">
	{#each avatars as pkg}
		<div class="card">
			<h3>{pkg.name}</h3>
			<p>{pkg.blurb}</p>
			{#if pkg.installer}
				<p><code>{pkg.installer.file}</code></p>
				<Link class="button" href={installerUrl(pkg.installer.file)} download>ダウンロード ({pkg.installer.version})</Link>
				<p class="small">ReFrameCore {pkg.installer.core} も一緒に入ります。</p>
			{:else}
				<p>準備中です。</p>
			{/if}
		</div>
	{/each}
</div>

<div class="card">
	<h3>りりかを使う方</h3>
	<p>りりかは別のパッケージ <strong>ReFrame MA Rebuild</strong> で対応しています。ダウンロードと使い方は専用のページにまとめています。</p>
	<Link class="button secondary" href="{base}/ma-rebuild/">ReFrame MA Rebuild のページへ</Link>
</div>

<div class="note">
	<p>
		共通部分の <strong>ReFrameCore</strong> は依存として一緒に入ります。別に入れる必要はありません。
	</p>
</div>

<details class="card">
	<summary>ReFrameCore だけを入れる / 更新する場合</summary>
	<p>
		アバター用のファイルを取り込めば ReFrameCore も最新版になるので、通常はこちらは不要です。
		アバター用を入れ直さずに ReFrameCore だけを更新したいときに使ってください。
	</p>
	{#if core}
		<p><code>{core.file}</code></p>
		<Link class="button secondary" href={installerUrl(core.file)} download>ダウンロード ({core.version})</Link>
	{:else}
		<p>準備中です。</p>
	{/if}
</details>

<h2>すでに入っている場合</h2>

<p>
	同じファイルで更新できます。入っている版より新しいものが公開されていれば、そちらに入れ替わります。すでに最新なら何も起きません。
</p>

<h2>VCC で管理したい場合</h2>

<p>
	上のファイルを取り込むと、VRChat Creator Companion (と ALCOM) に ReFrame
	の一覧が登録されます。以降は VCC の Manage Packages からも更新できます。
</p>

<p>
	一覧だけを先に登録しておくこともできます。<Link href={vccAddRepoUrl}>VCC に一覧を追加</Link>
	を押すか、VCC の Settings → Packages → Add Repository に次の URL を入れてください。
</p>

<pre><code>{site.listingUrl}</code></pre>

<h2>うまくいかないとき</h2>

<p>
	取り込んでも何も起きない場合は、Unity のプロジェクトが VPM
	に対応しているか確認してください。VRChat Creator Companion で作ったプロジェクトであれば対応しています。
</p>

<p>
	手動で入れる方法は <Link href="{base}/guide/">導入手順</Link> にあります。各パッケージの zip は
	<Link href="{base}/packages/">パッケージ</Link> から取得できます。
</p>

<Contact />

<div class="note">
	<p>
		配布しているファイルは <Link href="https://github.com/anatawa12/VPMPackageAutoInstaller">VPMPackageAutoInstaller</Link>
		(anatawa12 氏、MIT ライセンス) で作っています。
	</p>
</div>
