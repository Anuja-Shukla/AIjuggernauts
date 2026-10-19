---
layout: page
title: Contact Us
permalink: /contact/
---

Book a demo of AI Clinic or Chakravyuha AI, or tell us about an AI consulting or training project for your institution or business.

Prefer chatting? Message us on <a href="https://wa.me/917303559258" target="_blank" rel="noopener">WhatsApp at +91 73035 59258</a>.

<form action="https://formsubmit.co/intelliqueresearchschool@gmail.com" method="POST" class="contact-form">
  <input type="hidden" name="_subject" value="New message from AIjuggernauts contact form">
  <input type="hidden" name="_template" value="table">
  <input type="hidden" name="_captcha" value="true">
  <input type="hidden" name="_next" value="https://aijuggernauts.com/contact/?sent=true">

  <label for="name">Name</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="phone">Phone / WhatsApp (optional)</label>
  <input type="text" id="phone" name="phone">

  <label for="about">Interested in</label>
  <select id="about" name="interested_in">
    <option>AI Clinic</option>
    <option>Chakravyuha AI</option>
    <option>AI consulting</option>
    <option>AI-powered training</option>
    <option>Something else</option>
  </select>

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="5" required></textarea>

  <button type="submit">Send Message</button>
</form>

<p style="color: var(--muted); margin-top: 24px;">Looking for the free teaching tools? They now live on <a href="https://www.aistudytools.com/tools/">AIStudyTools</a>.</p>

<script>
(function () {
  var q = new URLSearchParams(location.search), about = q.get("about"), sel = document.getElementById("about");
  var MAP = { healthx: "AI Clinic", skillx: "AI-powered training" }; if (about) about = MAP[about.toLowerCase()] || about;
  if (about && sel) {
    [].forEach.call(sel.options, function (o) { if (o.text.toLowerCase() === about.toLowerCase()) sel.value = o.value; });
    var msg = document.getElementById("message");
    if (msg && !msg.value && /clinic|chakravyuha|training/i.test(about)) msg.value = "I would like to book a demo of " + about + ".";
  }
  if (q.get("sent")) {
    var f = document.querySelector(".contact-form");
    if (f) f.insertAdjacentHTML("beforebegin", '<p style="background:var(--panel);border:1px solid var(--border);border-left:4px solid var(--accent);border-radius:12px;padding:14px 18px;">Thank you. Your message has been sent and we will get back to you shortly.</p>');
  }
})();
</script>
