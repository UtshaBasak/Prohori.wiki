# Supply Chain

Check packages, lockfiles, AI model files and browser extensions before they cause harm.

> Since v1.5.0.

- **Is this package what it seems?** `prohori pkg check requets` finds names one letter from a popular
  PyPI or npm package, and look-alike characters. Offline; with `--online` it asks the registry whether the
  package exists and how old it is. AI assistants make names up, and attackers register them.
- **Known malicious packages:** `prohori pkg update` downloads the public OpenSSF list. Look-ups are then local,
  and the AI-agent guard refuses to install what is on it.
- **Lockfiles:** `prohori pkg lock uv.lock` finds packages without a hash and unusual sources.
- **Model files:** `prohori model scan model.pt` says what loading a pickle, joblib, PyTorch, skops, Keras or
  safetensors file would run, without loading it.
- **Browser extensions:** `prohori extensions check` says in plain words what each extension in Chrome, Edge, Brave
  and Firefox could do, and which ask for more than at the last look. `prohori extensions block ID` switches one
  off in Chrome, Edge or Brave (through the Prohori service, with an administrator prompt) and `unblock` takes it
  back. Firefox is left out: its policy deletes the extension's data. The Prohori service also looks at your
  extensions every hour and alerts when one can do clearly more than before (PRH-WIN-017).

- **Links and messages:** `prohori url check URL` says which site a link really goes to, and `prohori url message
  FILE` looks at a saved e-mail's sender, links and attachments. Both work offline and open nothing. By its address
  alone only a small part of phishing sites is noticed.
- **Downloaded programs:** the Prohori service alerts on the first run of a downloaded program without a trusted
  signature (PRH-WIN-018); a playbook in your policy can hold it until you let it run. `prohori downloads check FILE`
  says where a file came from.

**Coming in v1.11.0:** Rust and Go as well (`prohori pkg check -e crates NAME`, `-e go`, `Cargo.lock` and `go.sum`), and with `--online` who published the newest version: somebody new, or by hand after versions that
were built in public, as after a stolen account.

"Nothing found" never means "safe": it means that nothing was found.
