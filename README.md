# MojoBot
a TopoMojo lab on a deliberately vulnerable Qwen2.5:3b agent (LangChain, FastAPI, Ollama) to teach prompt injection and excessive agency (OWASP LLM01/LLM06), and patched it by replacing an unrestricted subprocess tool with an allowlisted read-only log reader, with Python checks that verify the fix.
