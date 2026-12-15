# Vite+'s official toolchain image: Debian bookworm, the global `vp` CLI, git, ssh and a
# non-root `vp` user with passwordless sudo. It ships no Node on purpose: `vp env` installs
# the version `engines.node` declares. A Dockerfile rather than an `image` field so that
# Dependabot's docker ecosystem can bump the digest.
FROM ghcr.io/voidzero-dev/vite-plus:1.10.0@sha256:957b6ca9cd859e902b1f7ad41fc280dfeb9b7756f7c994fc7e75474cfa7c69bc

# Agent CLIs from each vendor's official installer, into ~/.local/bin. Not pinned: they do
# not touch build output, and old versions get cut off server-side. Rebuild to update.
# The ~/.agents subdirectories are created here because a named volume mounted over
# ~/.agents (devcontainer.json) starts as a copy of them, owned by `vp`; Codex refuses to
# start when CODEX_HOME does not exist.
# pipefail: without it `curl … | bash` exits 0 when the download fails, and the image
# builds without that CLI. PATH is set first so the installers find ~/.local/bin on it and
# the closing `--version` calls prove every CLI landed.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ENV PATH="/home/vp/.local/bin:${PATH}"
RUN curl -fsSL https://claude.ai/install.sh | bash \
 && curl -fsSL https://chatgpt.com/codex/install.sh | sh \
 && curl -fsSL https://cursor.com/install | bash \
 && mkdir -p "$HOME/.agents/claude" "$HOME/.agents/codex" "$HOME/.agents/cursor" "$HOME/.agents/gh" \
 && claude --version && codex --version && cursor-agent --version

# Git signs every commit with the key the forwarded ssh-agent holds, so neither a key nor
# the host's git config enters the container. Name and email are repo-scoped, in the
# workspace's .git/config (AGENTS.md); useConfigOnly stops git guessing vp@<container>
# when they are missing. allowed_signers, which `%G?` needs to print G, is written from
# the agent on every start (postStartCommand in devcontainer.json).
RUN sudo git config --system gpg.format ssh \
 && sudo git config --system gpg.ssh.defaultKeyCommand "ssh-add -L" \
 && sudo git config --system gpg.ssh.allowedSignersFile "~/.config/git/allowed_signers" \
 && sudo git config --system commit.gpgSign true \
 && sudo git config --system tag.gpgSign true \
 && sudo git config --system user.useConfigOnly true

# Colima's virtiofs can report the bind-mounted workspace's root as owned by root, and
# git then refuses it as "dubious ownership". That check guards repos owned by another
# user on a shared machine; this container has one user and only the workspace.
RUN sudo git config --system safe.directory '*'

# The container trusts no SSH host on its own, so `git push` over SSH fails with "Host key
# verification failed". GitHub's published keys go in the system-wide file, which leaves
# ~/.ssh free and is read by every user. When GitHub rotates a key, update known_hosts.
COPY known_hosts /etc/ssh/ssh_known_hosts
