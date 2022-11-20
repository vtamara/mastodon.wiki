2022-11-19
As base I used  github.com:matthewford/mastodon branch 3.1 because it started to add support for ruby 3.1 that is the default ruby version in adJ 7.2.


I could follow installation instructions practically without issue up to:
```
RAILS_ENV=production bundle exec rake mastodon:setup
```
That failed in what I think was the last step with:

```
All done! You can now power on the Mastodon server 🐘                                                                                                           
                                                                                                                                                                
Do you want to create an admin user straight away? Yes                                                                                                          
rake aborted!                                                                                                                                                   
LoadError: cannot load such file -- net/pop                                                                                                                     
/var/www/bundler/ruby/3.1/gems/bootsnap-1.14.0/lib/bootsnap/load_path_cache/core_ext/kernel_require.rb:29:in `require'
```

After adding net-pop to Gemfile and running again:

```
LoadError: cannot load such file -- net/imap                                                                                                                    
/var/www/bundler/ruby/3.1/gems/bootsnap-1.14.0/lib/bootsnap/load_path_cache/core_ext/kernel_require.rb:29:in `require'   
```
