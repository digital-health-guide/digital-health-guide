<script>
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import SkipLink from '#lib/lily/components/SkipLink.svelte';
	import Header from '#lib/lily/components/Header.svelte';
	import SearchGate from '#lib/components/SearchGate.svelte';
	import Footer from '#lib/lily/components/Footer.svelte';
	import PickerBar from '#lib/lily/helpers/picker-bar/index.ts';
	// The picker menus' option lists are left empty while prerendering: written
	// into every page they bloat the build past GitHub Pages' 1 GB limit.
	import { browser } from '$app/env';
	import { REPOSITORY, PROJECT_LINKS, THEMES, THEME_LABELS } from '#lib/site.js';
	import { LOCALES, LOCALE_LABELS, localePrefix } from '#lib/locales.js';
	import { stringsFor } from '#lib/strings.js';
	import {
		isLocalized,
		rememberReaderLocale,
		restoreReaderLocale,
		uiLocale
	} from '#lib/readerLocale.svelte.js';
	import '../styles/site.css';

	let { children } = $props();

	// A locale's own pages use that locale; the shared reference pages (no locale
	// in the URL) use the locale the reader was last reading.
	const currentLocale = $derived(uiLocale(page.data?.doc));
	onMount(restoreReaderLocale);
	$effect(() => {
		const doc = page.data?.doc;
		if (isLocalized(doc)) rememberReaderLocale(doc.locale);
	});

	const alternates = $derived(page.data?.alternates ?? []);
	const t = $derived(stringsFor(currentLocale));
	const home = $derived(`${localePrefix(currentLocale)}/`);

	// "Contents" is the current locale's own home page; the reference pages
	// (glossary, index, style guide, spec) are not translated, so they have
	// exactly one route shared by every locale.
	const links = $derived([
		{ href: home, label: t.navContents },
		{ href: '/glossary/', label: t.navGlossary },
		{ href: '/subject-index/', label: t.navIndex },
		{ href: '/style-guide/', label: t.navStyleGuide },
		{ href: '/spec/', label: t.navSpecification }
	]);

	const current = (href) => (page.url.pathname === href ? 'page' : undefined);

	/** Navigate to the equivalent page in the newly-chosen locale. */
	function handleLocaleChange(locale) {
		if (locale === currentLocale) return;
		const alternate = alternates.find((a) => a.locale === locale);
		goto(alternate?.route ?? `${localePrefix(locale)}/`);
	}
</script>

<SkipLink href="#main" label={t.skipToMain} />

<Header label={t.siteHeader} class="site-header">
	<div class="site-header-inner">
		<a class="site-brand" href={home}>
			<img src="/icon-600.png" alt="" aria-hidden="true" width="32" height="32" />
			<span>{t.siteBrand}</span>
		</a>
		<nav class="site-nav" aria-label={t.mainNav}>
			{#each links as link (link.href)}
				<a href={link.href} aria-current={current(link.href)}>{link.label}</a>
			{/each}
			<a href={REPOSITORY}>{t.navGitHub}</a>
		</nav>
		<div class="site-tools">
			<PickerBar
				links={PROJECT_LINKS}
				messages={{
					link: t.pickerLink,
					theme: t.pickerTheme,
					locale: t.pickerLocale,
					textSize: t.pickerTextSize,
					share: t.pickerShare,
					search: t.pickerSearch,
					searchInput: t.pickerSearchInput,
					searchSubmit: t.pickerSearchSubmit
				}}
				themesUrl="/themes/"
				themes={browser ? THEMES : []}
				themeProps={{
					themeLabels: THEME_LABELS,
					sortThemes: false,
					storageKey: 'digital-health-guide-theme',
					detectFromSystem: true
				}}
				locales={browser ? LOCALES.map((l) => l.slug) : []}
				localeProps={{
					localeLabels: LOCALE_LABELS,
					value: currentLocale,
					onChange: handleLocaleChange
				}}
				sizes={['small', 'medium', 'large', 'x-large']}
				textSizeProps={{ storageKey: 'digital-health-guide-text-size', defaultValue: 'medium' }}
				shareProps={{ copyLabel: t.pickerShareCopyLink, copiedLabel: t.pickerShareCopied }}
			/>
		</div>
	</div>
</Header>

<main id="main" class="site-main">
	<SearchGate {children} />
</main>

<Footer label={t.siteFooter} class="site-footer">
	<div class="site-footer-inner">
		<p>
			<em>{t.siteBrand}</em> — {t.footerDescription}{t.footerLedByBefore}<a
				href="https://linkedin.com/in/joelparkerhenderson">Joel Parker Henderson</a
			>{t.footerLedByAfter}{t.footerBuiltWith}<a href="https://github.com/LilyDesignSystem"
				>{t.footerLilyLink}</a
			>.
		</p>
		<div class="site-footer-links">
			<a href={REPOSITORY}>{t.footerGitHub}</a>
			<a href="https://gitlab.com/digital-health-guide/digital-health-guide">{t.footerGitLab}</a>
			<a href="https://codeberg.org/digital-health-guide/digital-health-guide">{t.footerCodeberg}</a>
			<a href="/spec/">{t.footerSpecification}</a>
		</div>
	</div>
</Footer>
