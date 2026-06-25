# CMNS2016edu-game-site
A website contain chatbot and video
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Single-player Games × Children's Education</title>

<style>
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
  background: #f4f6fb;
  color: #333;
  line-height: 1.6;
}

.container {
  max-width: 760px;
  margin: 48px auto;
  background: #ffffff;
  padding: 32px 36px;
  border-radius: 14px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
}

h1 {
  text-align: center;
  color: #1f2937;
  margin-bottom: 8px;
}

.subtitle {
  text-align: center;
  color: #6b7280;
  font-size: 14px;
  margin-bottom: 32px;
}

/* ===== Video Section ===== */
.video-box {
  margin-bottom: 40px;
}

.video-box h3 {
  margin-bottom: 12px;
  color: #1f2937;
}

.video-wrapper {
  position: relative;
  width: 100%;
  padding-bottom: 56.25%; /* 16:9 */
  background: linear-gradient(135deg, #1e1e2f, #2a2a4a);
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
}

.video-wrapper .play-btn {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 54px;
  color: #ffffff;
  background: rgba(59, 130, 246, 0.75);
  width: 84px;
  height: 84px;
  line-height: 84px;
  text-align: center;
  border-radius: 50%;
  transition: background 0.2s ease;
}

.video-wrapper:hover .play-btn {
  background: rgba(59, 130, 246, 0.95);
}

.video-wrapper .vid-tip {
  position: absolute;
  bottom: 14px;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 12px;
  color: #d1d5db;
}

/* ===== Chatbot ===== */
.chat-box h3 {
  margin-bottom: 12px;
  color: #1f2937;
}

.chat-window {
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  height: 360px;
  padding: 16px;
  overflow-y: auto;
  background: #f9fafb;
  margin-bottom: 14px;
  font-size: 14px;
}

.msg {
  margin-bottom: 12px;
  line-height: 1.7;
}

.msg.user {
  color: #2563eb;
}

.msg.bot {
  color: #111827;
}

.msg .label {
  font-weight: 600;
  margin-right: 6px;
}

.chat-input {
  display: flex;
  gap: 10px;
}

.chat-input input {
  flex: 1;
  padding: 12px 14px;
  border-radius: 10px;
  border: 1px solid #d1d5db;
  font-size: 14px;
  outline: none;
}

.chat-input input:focus {
  border-color: #3b82f6;
}

.chat-input button {
  padding: 12px 20px;
  border-radius: 10px;
  border: none;
  background: #3b82f6;
  color: #ffffff;
  font-size: 14px;
  cursor: pointer;
}

.chat-input button:hover {
  background: #2563eb;
}

/* ===== Contact ===== */
.contact-box {
  margin-top: 40px;
  padding-top: 24px;
  border-top: 1px solid #e5e7eb;
}

.contact-box h3 {
  color: #1f2937;
  margin-bottom: 8px;
}

.contact-box p {
  font-size: 14px;
  color: #374151;
}

.contact-box a {
  color: #3b82f6;
  text-decoration: none;
}

.contact-box a:hover {
  text-decoration: underline;
}

.note {
  display: block;
  margin-top: 8px;
  color: #9ca3af;
  font-size: 12px;
}
</style>
</head>

<body>

<div class="container">
  <h1>🎮 Single-player Games × Children's Education</h1>
  <p class="subtitle">Explainer video & curated Q&A assistant</p >

  <!-- ===== Video Section ===== -->
  <section class="video-box">
    <h3>📺 Explainer Video</h3>
    <div class="video-wrapper" onclick="window.open('https://www.bilibili.com/video/BV1ztEA6xEHn/?spm_id_from=333.1387.homepage.video_card.click&vd_source=37d3cdcbc86d30e9e75853431bb02696','_blank')">
      <div class="play-btn">▶</div>
      <span class="vid-tip">
        This video is private. Click to open on Bilibili.
      </span>
    </div>
    <small class="note">
      Note: Embedded playback is disabled because this video is set to private by the uploader.
      On slow networks, please open it directly on Bilibili.
    </small>
  </section>

  <!-- ===== Chatbot ===== -->
  <section class="chat-box">
    <h3>💬 Education Q&A Assistant</h3>
    <div class="chat-window" id="chatWindow">
      <div class="msg bot">
        <span class="label">🤖 Assistant:</span>
        Hello! I can answer 25 carefully selected questions about how single-player games influence children's education.<br><br>
        Try asking: <em>Why is it valuable when a child stays stuck on the same level?</em>
      </div>
    </div>
    <div class="chat-input">
      <input
        type="text"
        id="chatInput"
        placeholder="Type your question..."
        onkeydown="if(event.key==='Enter')sendMsg()"
      />
      <button onclick="sendMsg()">Send</button>
    </div>
  </section>

  <!-- ===== Contact ===== -->
  <section class="contact-box">
    <h3>📮 Contact</h3>
    <p>If your question is outside the knowledge base, please contact us:</p >
    <p><a href=" ">xinyuel624@gmail.com</a ></p >
  </section>
</div>

<script>
/**
 * ============================================================
 * Knowledge Base: 25 Q&A pairs (English)
 * Matching: keyword-based (case-insensitive)
 * ============================================================
 */
const KB = [
  {
    keys: ["stuck","same level","not quitting","persistence","repeatedly"],
    a: "This is more likely a sign of deep thinking. The child repeatedly tests possibilities and reconstructs logical rules. This kind of 'inefficient persistence' builds abstract logical thinking and is more valuable than immediately moving to a new game."
  },
  {
    keys: ["hint","give answer","direct answer","spoiler"],
    a: "Prioritize protecting the child's autonomy to experiment. Ask guiding questions (e.g., 'Do you think this repeating symbol might be a clue?') instead of giving direct answers, so they learn to deduce rules themselves."
  },
  {
    keys: ["unique mechanic","cognitive stimulation","spatial mapping"],
    a: "For example, some games require maintaining two coordinate systems (entrance/exit) simultaneously, adding a 'spatial mapping' layer that strengthens working memory and spatial transformation skills."
  },
  {
    keys: ["instant feedback","planning habit","milestone reward","real-life transfer"],
    a: "With proper guidance, this transfers well. Parents can design milestone rewards for homework, helping children apply the planning framework built in games to real-life tasks."
  },
  {
    keys: ["death mechanic","growth mindset","failure","retry"],
    a: "Death mechanics teach that failure leads to progress—each failure helps remember the map. Repeated retries train a growth mindset and reshape the brain's response to setbacks."
  },
  {
    keys: ["wordless","non-verbal","empathy","emotional education"],
    a: "Wordless design removes language barriers, forcing children to fill content with their own emotional experiences. This creates deep empathic projection that verbal instruction cannot achieve."
  },
  {
    keys: ["virtual pet","feeding","responsibility","real-life responsibility"],
    a: "The core difference is feedback timing. Games provide immediate rewards; real life offers delayed, weaker feedback. Adding clear positive feedback in real life helps transfer responsibility."
  },
  {
    keys: ["textbook","presentation","interactivity","cause and effect"],
    a: "Interactivity is key. Game elements instantly change the environment, helping children understand 'elements drive outcomes.' Static textbooks lack this. Converting concepts into interactive simulations solves this gap."
  },
  {
    keys: ["pathfinding","navigation","spatial awareness","real-world navigation"],
    a: "Single-player games train spatial cognition and path recognition based on environmental cues. Explaining these in-game logics makes it easier for children to apply them to real-world navigation."
  },
  {
    keys: ["stress","high-pressure","emotion","empathy","teammate feelings"],
    a: "Stress amplifies communication emotions. Debriefing after gameplay and helping children understand teammates' perspectives is excellent empathy training."
  },
  {
    keys: ["grabbing controller","control","collaboration","cooperation"],
    a: "This usually reflects anxiety about collaborative uncertainty. Split tasks clearly so each person owns a fixed role, gradually building collaboration habits rather than treating it as mere control-seeking."
  },
  {
    keys: ["game rules","homework","creativity","rewriting rules"],
    a: "This signals creative awakening. It shows the child understands that 'rules can be rewritten and text is a rule carrier'—a highly valuable form of creativity."
  },
  {
    keys: ["personal interpretation","over-interpretation","meaning-making"],
    a: "Personal interpretation is the most valuable part of single-player games. Children assign personal meaning to game elements, exercising meaning-making and empathy. There is no such thing as 'over-interpretation' here."
  },
  {
    keys: ["waiting time","patience","controllability","time perception"],
    a: "In games, waiting is controllable and predictable; in real life, it is often passive and uncontrollable, which stretches perceived duration. This is a normal cognitive difference."
  },
  {
    keys: ["walkthrough","guide","learning strategy","framework-first"],
    a: "This is a 'framework-first, practice-later' strategy. Classrooms often go detail-first, then whole. The child simply prefers a different sequence. Aligning strategies improves adaptation."
  },
  {
    keys: ["cannot explain","tacit knowledge","understanding","problem solving"],
    a: "Yes. This is tacit knowledge—being able to solve puzzles and feel satisfaction proves rule mastery. Verbal articulation is not required for understanding."
  },
  {
    keys: ["role-play","identity exploration","self-experiment","identity"],
    a: "This is a healthy identity experimentation space where children safely try different selves. It is a normal part of adolescent identity formation and needs no correction if social functioning is intact."
  },
  {
    keys: ["immersion","quiet focus","internalization","solitude","connection"],
    a: "Quiet internalization itself is a valuable outcome. Children sense themes of solitude, connection, and journey. Such deep emotional resonance lasts longer than surface-level expression."
  },
  {
    keys: ["inner debate","moral awakening","moral reasoning"],
    a: "This indicates the child is moving beyond binary right/wrong thinking toward understanding moral complexity—far more valuable than rote moral dictation."
  },
  {
    keys: ["moral dilemma","moral choice","moral development","greater good","sacrifice"],
    a: "It shows the child grasps both rule necessity (e.g., sacrificing for the greater good) and retains empathy for individual suffering. This tension between 'cold rationality and warm empathy' marks mature moral development."
  },
  {
    keys: ["mod","cultural creation","chinese culture","cultural identity"],
    a: "Using MODs to deconstruct and recreate cultural knowledge builds deeper cultural identity than rote memorization—combining creativity with cultural transmission."
  },
  {
    keys: ["patch notes","curiosity","learning motivation"],
    a: "Patch fixes spark curiosity. Starting from familiar gameplay to ask 'why was this changed?' triggers active learning better than introducing textbook facts directly."
  },
  {
    keys: ["sharing experience","helping others","empathy","low mood"],
    a: "When children understand a game's uplifting message and share it to help others (e.g., a neighbor in low spirits), this represents the highest outcome of empathy education."
  },
  {
    keys: ["team game","division of labor","collaboration","roles"],
    a: "Team games require explicit role division (e.g., chopping, cooking, plating). Games without fixed roles force children to negotiate collaboration dynamically—both train understanding of social division of labor."
  },
  {
    keys: ["anger","emotion regulation","managing frustration","guidance"],
    a: "Anger signals goal investment; the game merely reveals pre-existing emotion-regulation gaps. This creates an ideal opportunity to coach emotional management skills."
  }
];

const chatWindow = document.getElementById('chatWindow');

function addMsg(cls, html) {
  const d = document.createElement('div');
  d.className = 'msg ' + cls;
  d.innerHTML = (cls === 'user'
    ? '<span class="label">🧑 You:</span> '
    : '<span class="label">🤖 Assistant:</span> ') + html;
  chatWindow.appendChild(d);
  chatWindow.scrollTop = chatWindow.scrollHeight;
}

function sendMsg() {
  const inp = document.getElementById('chatInput');
  const text = inp.value.trim();
  if (!text) return;
  addMsg('user', escapeHtml(text));
  inp.value = '';

  setTimeout(() => {
    addMsg('bot', answer(text));
  }, 300);
}

function answer(q) {
  const low = q.toLowerCase().replace(/\s+/g, '');
  let best = null;
  let bestScore = 0;

  for (const item of KB) {
    let score = 0;
    for (const k of item.keys) {
      if (low.includes(k.toLowerCase().replace(/\s+/g, ''))) {
        score++;
      }
    }
    if (score > bestScore) {
      bestScore = score;
      best = item.a;
    }
  }

  return best
    ? best
    : 'This question is outside the current knowledge base.<br>Please contact us at: <b>education-game@example.com</b>';
}

function escapeHtml(s) {
  return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
}
</script>

</body>
</html>
