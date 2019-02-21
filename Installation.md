Install the gem with the following command:

`sudo gem install --no-wrappers kf_decoder-0.1.2.gem `

`--no-wrappers` is required to work around a bug resulting in a broken pipe error for calls to the fix_tiff binary when running ruby under rbenv.