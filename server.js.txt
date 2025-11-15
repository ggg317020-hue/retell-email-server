import express from "express";
import nodemailer from "nodemailer";

const app = express();
app.use(express.json());

// env variables
const PORT = process.env.PORT || 3000;
const EMAIL_USER = process.env.EMAIL_USER;
const EMAIL_PASS = process.env.EMAIL_PASS;
const SCRIPT_LINK = process.env.SCRIPT_LINK;

// gmail transporter
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: EMAIL_USER,
    pass: EMAIL_PASS
  }
});

// default route
app.get("/", (req, res) => {
  res.send("Retell email server is running");
});

// endpoint retell calls
app.post("/send-email", async (req, res) => {
  try {
    const { email, name, niche_business } = req.body;

    if (!email) {
      return res.status(400).json({ success: false, error: "Missing email" });
    }

    const displayName = name || "there";
    const niche = niche_business || "your niche";

    const mailOptions = {
      from: `"Your Agency" <${EMAIL_USER}>`,
      to: email,
      subject: "Your free phone script",
      text: `
Hi ${displayName},

as promised on the call, here is the phone script our ${niche} clients are using to increase bookings.

Download here:
${SCRIPT_LINK}

Best regards,
Your Agency
      `.trim()
    };

    await transporter.sendMail(mailOptions);

    return res.json({ success: true });
  } catch (err) {
    console.error("EMAIL ERROR:", err);
    return res.status(500).json({ success: false, error: "Failed to send email" });
  }
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
