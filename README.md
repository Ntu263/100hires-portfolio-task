# 100Hires Portfolio Task

## Tools Installed
- Cursor IDE
- Claude Code (Anthropic CLI coding agent)
- Codex (OpenAI CLI coding agent)

## Steps Completed

### Setting up the AI tools
1. Installed Cursor IDE
2. Looked for "Claude Code" and "Codex" in Cursor's Extensions tab (Cmd+Shift+X) - could not find them there
3. Researched and found out Claude Code and Codex are not Cursor extensions - they are separate command-line tools (CLIs) that run inside Cursor's built-in terminal
4. Checked Node.js was installed (node -v -> v24.16.0), required to install both tools via npm
5. Installed Claude Code via npm and logged in
6. Installed Codex via npm and logged in

### Creating this portfolio repo
7. Created this public GitHub repository
8. Cloned it locally and opened it in Cursor
9. Wrote this README documenting the process

## Issues & Fixes

**Issue 1: Could not find "Claude Code" / "Codex" as Cursor extensions**
The original instructions said to install these as extensions, but neither tool exists in Cursor's Extensions marketplace.

Fix: Researched how these tools actually work and found they are CLI tools, installed via npm and run from Cursor's integrated terminal, not from the Extensions panel.

**Issue 2: npm install error**
Running `npm install -g @anthropic-ai/claude-code` failed with a permission error related to npm's default install folder.

Fix: Reconfigured npm to install global packages to a different folder, then re-ran the install command successfully.

## Notes
The most useful part of this task was figuring out, through research, that Claude Code and Codex are CLI tools rather than IDE extensions, and then troubleshooting a real npm installation issue rather than just following steps blindly.

I used Claude AI throughout this process to research how each tool works and to get guidance on the installation and troubleshooting steps.
