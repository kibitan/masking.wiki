## before release
 - changelog modify ([Unreleased] to [version number], add [Unreleased])
 - bump to version (`version.rb`, `Gemfile.lock`)

e.g. https://github.com/kibitan/masking/commit/d605de330c6756852c1f2a743f95221218adc301

## release(publish to RubyGems)
`rake release`

### (optional) GitHub package
`gem push --key github --host https://rubygems.pkg.github.com/kibitan pkg/masking-(version).gem`

## after release
 - version increment(version.rb, Gemfile.lock) to alpha version

e.g. https://github.com/kibitan/masking/commit/4879a7dd606693cdc183a6a3e07f594337b1677b
