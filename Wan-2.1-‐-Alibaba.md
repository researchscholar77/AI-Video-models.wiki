### Metadata

- Title:Revolutionary! Open Source & Local Video Model STOMPS on VEO 2

- URL:https://www.youtube.com/watch?v=kQYEE0BJgcU


### Highlights  
- [00:00:00] 🤖 Introduction to W 2.1, a free, open-source AI video generator by Alibaba that runs on consumer GPUs.  
- [00:01:04] 🎥 Demonstrations of complex motion generation without body part distortion—break dancing, skating panda, fencing eagle.  
- [00:02:33] 💻 Model runs on GPUs with under 9GB VRAM, making it accessible to many users with 30 series and above GPUs.  
- [00:04:54] ⚙️ Local installation via Comfy UI is straightforward, but latest GPUs (e.g., RTX 4090) face PyTorch CUDA compatibility issues.  
- [00:07:22] 🥇 W 2.1 compared to Google V2, often producing higher fidelity and more realistic video for free.  
- [00:13:16] 💍 Creative, quirky prompts like Shrek and Bigfoot’s wedding demonstrate strong character animation capabilities.  
- [00:18:04] 🚀 W 2.1 hailed as a potential “stable diffusion moment” for video generation, with active community development underway.  

### Key Insights  
- [00:00:00] 🤖 **W 2.1 marks a turning point in AI video generation:** Comparable to the impact Stable Diffusion had on AI image generation, W 2.1 brings cutting-edge video generation to the masses by being open-source, free, and runnable on consumer-grade hardware. This democratizes access and accelerates innovation.  
- [00:01:04] 🎥 **Exceptional handling of complex human motion:** Unlike many AI video generators that distort limbs or merge body parts, W 2.1 produces fluid, realistic motion in challenging scenarios such as dancing or sports, indicating advanced temporal consistency and spatial understanding in its neural networks.  
- [00:02:33] 💻 **Low VRAM requirements expand accessibility:** By requiring less than 9GB VRAM, W 2.1 can run on mid-tier GPUs (e.g., RTX 3060, RTX 2060 with 6GB reportedly able to run it), vastly increasing the number of users who can generate videos locally without expensive hardware. This also implies efficient model architecture and resource optimization.  
- [00:04:54] ⚙️ **Current limitations tied to software compatibility, not hardware:** The presenter’s struggles running W 2.1 on the RTX 4090 stem from PyTorch’s lagging support for CUDA 12.8 on Windows, highlighting the importance of software ecosystem maturity alongside hardware advances. Users on Linux or older GPUs face fewer issues, suggesting the model’s practical usability is already high for most.  
- [00:07:22] 🥇 **W 2.1 surpasses or matches paid models like Google V2:** In multiple real-world test prompts, W 2.1 delivers video outputs that are either comparable or superior in fidelity, realism, and prompt adherence. This challenges the dominance of expensive proprietary models and encourages open-source adoption for video generation.  
- [00:13:16] 💍 **Strong performance on creative, complex prompts:** The ability to generate scenes involving copyrighted or mythological characters with coherent movement and interaction shows that W 2.1 can handle nuanced storytelling and character representation, opening doors for creative industries like animation and advertising.  
- [00:18:04] 🚀 **Community involvement will drive future improvements:** Being open source means developers can optimize the model, reduce hardware requirements, create fine-tuned versions (e.g., anime style), and integrate with other tools (like Lura) to enhance performance and versatility. This community-driven development can rapidly evolve W 2.1’s capabilities and applications.

### Additional Observations  
- The model’s multilingual support and visual effects integration increase its utility across global markets and diverse creative needs.  
- The presenter emphasizes the importance of prompt design and input images for guiding video generation, which remains a key factor in output quality.  
- While some edge cases (e.g., CCTV footage style, highly dynamic backgrounds) still challenge the model, these are areas for future refinement.  
- The comparison with Google V2 consistently demonstrates how close open-source models have come to matching proprietary giants, suggesting a shift in the AI video generation landscape.  
- The demonstrated ease of use with Comfy UI and free web interfaces lowers the barrier to entry, making AI video generation accessible even to hobbyists and smaller studios.  

This comprehensive review and testing of Alibaba’s W 2.1 model underscores a pivotal moment in AI video generation technology, highlighting its accessibility, quality, and transformative potential in the creative industry.

- Tags: Summary



-- With NoteGPT



### Notes

- ([00:00](https://www.youtube.com/watch?v=kQYEE0BJgcU&t=0s)) ### Summary of Video Transcript on W 2.1 AI Video Generator by Alibaba

- **[00:00:00 → 00:02:33] Introduction to W 2.1 AI Video Generator and Capabilities**

The video opens with the announcement of a new open-source AI video generator called W 2.1, developed by Alibaba. This model is described as a "stable diffusion moment" for AI video generation, meaning it represents a significant breakthrough in the field by combining high quality with accessibility and efficiency. Alibaba’s W 2.1 ranks number one on V bench, outperforming both open-source and commercial competitors, solidifying its position as a state-of-the-art tool.

The demo footage demonstrates the model’s ability to generate complex human motions, including a woman riding a horse, an ice dancer, and a breakdancer, all without the common AI video generation issue of distorted or morphed body parts. The model handles diverse scenes such as a panda on a skateboard, a bald eagle in a fencing competition, men diving, and even food being cut realistically, showcasing impressive physics and natural appearance.

The model also supports abstract and cinematic quality videos, such as vines climbing a window, and it integrates text generation with visual effects, supporting multilingual inputs. Notably, the hardware requirements are consumer-friendly, needing just under 9 GB of VRAM, making it accessible for many users with GPUs from the 30 series and above. Being open source, W 2.1 allows for community-driven improvements and optimizations over time.

- **[00:02:33 → 00:05:55] Model Variants, Access Methods, and Local Setup**

W 2.1 comes in four different model sizes, including a smaller 1.3-billion parameter model optimized for 480p and larger 14-billion parameter models capable of 720p generation. AI upscaling can be used for higher resolutions. The smaller model is recommended for most users due to VRAM constraints.

Free generation options include an official Hugging Face space, which is popular but congested, causing delays; a Chinese website requiring a Chinese phone number for account creation; and a Korean AI service offering limited free generations with W 2.1 recently added, though servers there are also busy.

For local usage, Comfy UI provides native support for W 2.1, making setup straightforward. Users download the model files and example workflows, then import these into Comfy UI. However, there are compatibility challenges for some users with the latest GPUs like the RTX 4090 on Windows due to incomplete PyTorch support for CUDA 12.8. Linux users and those with older GPUs (30 and 40 series) reportedly have fewer issues. Some users have even managed to run the model on GPUs with as little as 6 GB VRAM (e.g., RTX 2060), highlighting its efficiency.

- **[00:05:55 → 00:08:20] First Generation Tests and Comparison to Google VO2**

The presenter tested W 2.1 against Google’s VO2, a commercial, paid video generation model previously considered top-tier. The first prompt involved a man sitting at a table eating nails from a large pile. W 2.1 produced a clear and realistic video closely matching the prompt, arguably better than VO2’s version, which showed slightly warped nails. This close quality despite W 2.1 being free and open source is remarkable.

- **[00:08:20 → 00:10:47] Anime Style Lemon Monster and Cat Eating Lemon**

Next, an anime-style prompt of a giant lemon monster destroying skyscrapers was tested. W 2.1 generated a dynamic and detailed animation with the monster smashing buildings, though with some minor glitches. VO2’s version was less animated and detailed, showing the monster getting angry but not interacting with the environment.

A subsequent test of a close-up of a cat eating a lemon showed W 2.1 producing a stop-motion-like video with observable but slightly unrealistic lemon munching effects. VO2’s version looked more realistic and fluid, earning it a slight edge, though W 2.1 remained very close in quality.

- **[00:10:47 → 00:12:47] CCTV Footage of Man Riding a Bullfrog**

A challenging prompt to simulate CCTV footage of a man riding a bullfrog at a gas station was tested. W 2.1 struggled here, producing a warped and unstable background with relatively static characters, indicating difficulty with this kind of scene. VO2 delivered a superior and more realistic video, with the man clearly riding the bullfrog. This was a clear win for VO2.

- **[00:12:47 → 00:14:46] Cinematic Wedding Ceremony with Shrek and Bigfoot**

A humorous prompt featuring Shrek and Bigfoot getting married tested the model’s ability to handle copyrighted and mythological characters. W 2.1 successfully generated stable and recognizable character animations with subtle environmental effects like twinkling lights and gentle cloth sway. The characters were well-separated and identifiable.

VO2 produced a visually cinematic scene with dynamic camera movement and plant animations but struggled with character clarity and subject confusion. The presenter gave W 2.1 the edge for this prompt due to better character stability and focus.

- **[00:14:46 → 00:16:13] VHS Christmas Video with Mini Nuclear Reactor Gift**

A home VHS-style Christmas video showing a child opening a present containing a glowing mini nuclear reactor was tested. W 2.1 generated a very impressive video with the glowing reactor and stable hand and child animation, despite a minor clipping issue with the box and tree. The video closely followed the prompt’s narrative.

VO2 produced a more polished nuclear reactor effect but failed to capture the Christmas morning vibe, instead resembling a YouTube product demonstration. Due to better prompt adherence, W 2.1 was declared the winner for this test.

- **[00:16:13 → 00:17:37] Cinematic Footage of Woman with Umbrella and Lemons Falling**

A difficult cinematic prompt featured a woman walking in New York City with lemons falling and bouncing off her umbrella. W 2.1 generated a video with the woman clearly visible, lemons falling and bouncing somewhat realistically, and additional rain effects. Some background elements like cars showed distortion and unnatural morphing, but the key interactions (lemons and umbrella) were convincing.

VO2’s version had more realistic background and woman but the lemons appeared fake, not interacting with the umbrella convincingly. Both models struggled with this complex physical interaction, but W 2.1’s generation was considered closer to the prompt and more visually coherent.

- **[00:17:37 → 00:18:59] Conclusion and Future Outlook**

The video concludes by praising W 2.1 as a groundbreaking AI video generation model that is open source, runs on consumer hardware, and competes with or surpasses state-of-the-art commercial models like Google VO2 in many respects. The accessibility of running it locally or for free via web services makes it a major milestone, potentially comparable to the stable diffusion revolution in AI image generation.

The community is actively working on further optimization, integration with tools like Lora for fine tuning, and hopes for specialized versions such as anime-focused models. The presenter expresses excitement for local testing once compatibility issues with newer GPUs are resolved and teases upcoming videos on related AI updates like GPT-4.5.

Viewers are encouraged to try running W 2.1 locally and share their experiences, highlighting the model’s potential to democratize high-quality AI video generation.

---

This comprehensive summary covers the full length of the video transcript, structured according to the natural topic transitions and timestamps in the original content, and totals over 1100 words.

- Tags: Chapter Summary

- ([00:00](https://www.youtube.com/watch?v=kQYEE0BJgcU&t=0s)) ### Summary  
The video transcript provides an in-depth review and demonstration of W 2.1, an open-source AI video generation model developed by Alibaba. This model represents a significant milestone in AI video generation, comparable to "stable diffusion" for images, as it delivers state-of-the-art results that can be run on consumer-grade hardware for free. W 2.1 has achieved a number one ranking on the V bench leaderboard, outperforming both closed-source and open-source competitors. The video highlights its impressive ability to generate complex, high-fidelity videos featuring realistic motion, stable body parts, and natural physics effects.

The presenter explores various use cases and demos, including scenes of a dancer on ice, a panda skateboarding, food being sliced realistically, and cinematic-quality animations like vines growing and a giant lemon monster destroying buildings. The model supports multilingual text prompts and visual effects, requiring relatively low VRAM (under 9GB), making it accessible to many users with mid-range GPUs. Several options for using W 2.1 are discussed, including free web-based platforms such as Hugging Face, a Chinese site (requiring a Chinese phone number), and Korea AI, as well as running the model locally via Comfy UI.

The presenter also details technical challenges encountered when running the model on the latest GPUs due to PyTorch and CUDA compatibility issues but notes that many consumer GPUs (RTX 20, 30, and 40 series) should work well. Extensive comparisons are made between W 2.1 and Google’s V2, a paid and previously top-performing video generator. In several tested prompts, W 2.1 either matches or surpasses Google V2 in video quality, animation fidelity, and prompt adherence, especially impressive considering W 2.1 is free and open source.

The video closes by emphasizing W 2.1’s potential as a game-changing tool in AI video generation, encouraging users to experiment with local installations and look forward to community-driven improvements such as model fine-tuning and efficiency enhancements. The presenter also teases an upcoming video on GPT 4.5.
