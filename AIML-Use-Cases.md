Here's a mermaid diagram of potential AI/ML model use cases. I'm hoping to be able to demonstrate Mermaid's newest layout options for mindmaps here, soon.

```mermaid
---
title: GPU Use Cases
config:
   theme: ec
   layout: elk
---
mindmap
  root((mindmap))
    Origins
    Uses((Customer Activities / Use cases))
      Generate images & videos
      edit & restore images
      Generate speech
      transcribe speech
      generate text
        "128/128 Chat / Everyday answers"
        "writing"
        "128 -> 1K / 2K / 4K+ explain, describe"
        "Coding"
        "Math"
        "Reasoning"
        "Web Search"
        "Deep Research"
        "4K+ -> 128K Summarization"
      caption images & video
      Make 3D stuff
      Generate music
      Extract text from images
      detect objects in images
      make predictions
      classification

    LBs((benchmarks & leaderboards))
      MLPerf
      LmArena
      HuggingFace LBs
        Open LLM LB
        Trending
      SEAL LLM LBs
        Humanities Last Exam
      SWE-bench
    Hardware Families
        Oak Stream
        Diamond Rapids
        Coral Rapids
    Birch Stream
        Granite Rapids
        Sierra Forest
        Clearwater Forest
    Eagle Stream
        Sapphire rapids
        Emerald Rapids
    Habana
        Gaudi 2
        Gaudi 3
    Xe
        Ponte Vecchio
        Falcon Shores
        Jaguar Shores
        Crescent Island
    Arc
        Battlemage

    Corp. Activities
        Long-term regression testing
        Customer use validation
        Framework validation
        Benchmark & Publish (possibly including MLperf)
```
