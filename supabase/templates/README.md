# LeadKeep auth emails
Applied in the Supabase dashboard (Auth > Emails). Subjects: recovery "Reset your LeadKeep password"; confirmation "Confirm your LeadKeep email".
SMTP: smtp.resend.com, port 465, user resend, password = RESEND_API_KEY (secret, never in repo), sender LeadKeep <alerts@mail.orbit-online.com>.
Auth Site URL: https://app.orbit-online.com ; Redirect URLs: https://app.orbit-online.com/**
