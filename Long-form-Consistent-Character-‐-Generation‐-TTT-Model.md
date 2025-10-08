### Metadata

- Title:Finally! New AI Video ONE SHOTS Tom & Jerry Cartoons w CONSISTENT STORIES!

- URL:https://www.youtube.com/watch?v=CWSgZ-hEaAg


### Key Insights

- AI video generation quality has improved dramatically but generating longer coherent videos has remained a challenge until now.
- Test time training (TTT) layers added to pre-trained video transformer models enable generation of one-minute videos with strong temporal and character consistency.
- The model can tell complex, coherent stories with multiple shots, consistent characters, and visual storytelling cues without manual editing.
- Visual quality remains low and artifact-prone due to model size and limitations but storytelling coherence is the breakthrough.
- Detailed, scene-by-scene textual prompts guide the AI to produce these videos, and large language models can help generate these prompts.
- Multiple varied Tom and Jerry-themed demos show the AI’s ability to maintain narrative arcs, consistent objects, and characters.
- The approach outperforms prior state-of-the-art models in human evaluations.
- The code and training pipeline are open-source, but fine-tuning requires expertise and data.
- Future improvements include applying TTT to more powerful models and scaling to longer videos, potentially enabling full-length AI-generated cartoons.
- This research is a foundational step toward a future where AI video generation can produce minutes-long, coherent, complex stories on demand.

---

### Keywords

AI video generation, test time training, long-form video, transformer model, Tom and Jerry cartoons, temporal consistency, storytelling, diffusion model, video synthesis, open-source, prompt engineering, large language models, animation, video coherence, video generation research.



### Notes

- ([00:00](https://www.youtube.com/watch?v=CWSgZ-hEaAg&t=0s))

 ### Summary of Video Transcript: "One Minute AI Video Generation with Test Time Training"

- **[00:00:00 → 00:01:02] Introduction to AI Video Generation and New Breakthrough**  
AI video generation has dramatically improved in recent years, evolving from glitchy, incoherent clips into videos that can sometimes be indistinguishable from real footage. However, most AI-generated videos remain very short, typically only 5 to 20 seconds long. The exciting frontier is generating longer, coherent videos—potentially multiple minutes long—with consistent characters, scenes, and storytelling all produced in one go by the AI. The video introduces a cutting-edge research paper that pioneers this concept by generating a one-minute video using a method called test time training (TTT). While the output is still short and imperfect, this marks a significant step toward longer AI-generated video stories.

- **[00:01:02 → 00:03:21] Demonstration of the One-Minute Tom and Jerry AI-Generated Cartoon**  
The video showcases a fully AI-generated, unedited one-minute Tom and Jerry cartoon created by the model trained specifically on Tom and Jerry clips. The story opens with cars passing by, then follows Tom entering an elevator with a briefcase, working on a computer, and encountering Jerry, who mischievously sabotages the computer. The AI outputs multiple shots with consistent characters and objects, telling a coherent narrative: Tom’s workday interrupted by Jerry’s antics. The story proceeds with Tom chasing Jerry around an office, classic slapstick moments where Tom hurts himself, and the boss (a dog character) waiting for Tom’s meeting. The whole minute-long video is a single continuous generation, not stitched from separate prompts, highlighting the AI’s ability to maintain story flow and character consistency.

- **[00:03:21 → 00:05:07] Assessment of Visual Quality versus Storytelling**  
Despite the impressive storytelling, the visual fidelity is still rough—cars look bad, people appear as blobs, and character faces are mushy. However, the AI maintains consistent objects (like Tom’s briefcase) and conveys subtle visual storytelling, reminiscent of older cartoons relying heavily on non-verbal cues. The model captures key actions such as Jerry messing with wires, Tom’s frustrated reactions, and the classic chase scenes. The coherence of the story, timing, and character interactions far outweigh the raw video quality. For example, Tom checking his watch to indicate he’s late and the dog boss waiting are clever narrative details that the AI integrated seamlessly.

- **[00:05:07 → 00:06:51] How Test Time Training Enables Longer Videos and Prompting Details**  
The key to this breakthrough is “test time training,” where additional training layers are added to a pre-trained transformer video generation model, fine-tuned to produce minute-long videos with strong temporal and visual consistency. The paper provides multiple video demos beyond the Tom and Jerry example. The prompts used are very detailed and scene-by-scene, describing environments, character actions, and story beats, allowing the AI to follow complex instructions. Although writing such prompts is time-consuming, large language models (e.g., ChatGPT) can assist by generating these detailed prompts from simpler instructions, enabling users to create custom one-minute Tom and Jerry stories effortlessly.

- **[00:06:51 → 00:09:58] Additional Examples of AI-Generated Tom and Jerry Stories**  
Several more AI-generated clips demonstrate varied storylines:

  - Jerry tries to eat a giant piece of cheese, Tom cruelly teases him, Jerry retaliates by packing laundry and leaving, but Tom eventually reconciles by returning the cheese and helping Jerry move back in. This depicts a wholesome storyline with emotional beats.
  
  - Tom bakes a pie, Jerry spies on it and schematically tries to steal it, leading to a classic cat-and-mouse chase ending with Tom humorously injured and Jerry enjoying the pie.
  
  - An underwater adventure where Jerry searches for treasure with a map. Tom tries to catch him underwater, but Jerry ultimately finds the treasure while Tom is chased by a shark. This showcases the AI’s ability to invent new characters (e.g., the shark) and settings outside the training data.
  
  - A carnival scene where Tom and Jerry compete in carnival games involving a red ball and knocking over cans. Though the AI struggles with fine object interactions (e.g., the ball’s physics and path), it still maintains the overall story: Jerry wins the game and the trophy, Tom is frustrated.

These varied examples highlight the AI’s strength in maintaining character consistency, objects, and story arcs, even as the visual details and physics sometimes falter.

- **[00:09:58 → 00:15:17] Technical Insights and Model Evaluation**  
The paper explains that the test time training layers are more aggressive and expressive, effectively acting as neural networks embedded within the transformer’s hidden states. This innovation enables the generation of longer videos from a single continuous prompt. Human evaluations show the model outperforms competitors by a significant margin (34 ELO points), despite still having visual artifacts and quality limitations. The researchers attribute these issues to the relatively small 5-billion parameter pre-trained model used and note efficiency improvements are possible.

Comparisons with other methods show that the TTT model preserves temporal and character consistency better than alternatives, which tend to distort characters or environments and lose consistency over time or across scene changes.

- **[00:15:17 → 00:16:38] Open-Source Availability and Training Procedure**  
The project is open-source, including training and inference code for generating videos up to 63 seconds. The training pipeline involves gradually increasing video length—from 3-second clips for style and TTT integration, up to 63 seconds to extend context and story complexity. The underlying video generation architecture is based on COG Video X, a 5-billion parameter diffusion transformer model for text-to-video generation, enhanced with TTT layers.

However, the pre-trained Tom and Jerry model itself is not released; users must fine-tune their own models using appropriate datasets. This requires technical expertise and computational resources.

- **[00:16:38 → 00:17:34] Future Prospects and Potential Improvements**  
The presenter expresses excitement about applying test time training to more powerful video generation backbones, which would improve visual quality, coherence, and animation fidelity drastically. Scaling to longer videos—10 minutes or more—could enable fully AI-generated cartoon episodes customized by user prompts, including original characters and plots.

This research represents a major leap toward AI video generation that supports long-form content with consistent storytelling, characters, and objects.

- **[00:17:34 → 00:18:06] Closing Thoughts and Community Engagement**  
Viewers are invited to imagine the creative possibilities of having AI video generators capable of producing fully consistent, multi-minute stories with complex plots and characters. The presenter encourages community discussion on potential applications and future directions.

For ongoing updates and collaboration, the presenter recommends joining their Discord server and following their Twitter, where new AI research and projects are shared regularly.

---
---

### FAQ

**Q: What is test time training (TTT) in video generation?**  
A: TTT involves adding trainable layers to a pre-trained transformer model during inference, allowing the model to adapt and maintain temporal consistency over longer video sequences.

**Q: How long are the videos generated by this model?**  
A: Currently, the model generates about one minute (up to 63 seconds) of continuous video from a single prompt.

**Q: What kind of content was used to train the model?**  
A: The model was fine-tuned on Tom and Jerry cartoon clips to learn character appearances and typical story structures.

**Q: How good is the video quality?**  
A: The video quality is still rough with artifacts and low-fidelity visuals, but the storytelling and temporal consistency are impressive.

**Q: Is the model and code available?**  
A: Yes, the training and inference code is open-source on GitHub, but the pre-trained Tom and Jerry model is not publicly available.

**Q: Can this approach be applied to other video content?**  
A: Yes, in principle, the method can be applied to other datasets and characters, especially if fine-tuned accordingly.

**Q: What are the future directions for this technology?**  
A: Improving model size and quality, scaling to longer videos (10+ minutes), and creating customizable AI-generated video stories with higher visual fidelity.

---

This summary captures the core technical innovations, demonstrations, evaluations, and future potential of the one-minute AI video generation method using test time training, following the original transcript’s structure and content in detail.

- Tags: Chapter Summary



-- With NoteGPT