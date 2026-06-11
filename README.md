# Audio Cloud Upload Package

Upload the `q01` to `q10` folders to a static HTTPS file host.

The final URL pattern should look like:

`https://your-domain.example/audio/q01/prefix.mp3`
`https://your-domain.example/audio/q01/candidate_A.mp3`

After upload, run:

`python external_baselines/switch_wechat_audio_to_remote.py --base-url https://your-domain.example/audio`

Do not use ordinary share-page links from cloud drives. The URL must directly return the MP3 file.
