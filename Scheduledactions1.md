Scheduledactions1.md
Step 1 : Login to odoo
Step 2 : Click on Settings module
Step 3 : Click on Technical
Step 4 : In Technical click on Automation
Step 5 : Click on Scheduled Actions
Step 6 : In that Auto send Interview email
Code :
# Fetch all applicants in the "Shortlisted" stage
domain = [('stage_id.name', 'ilike', 'Shortlisted')]
applicants = env['hr.applicant'].search(domain)
for applicant in applicants:
    if not applicant.email_from:
        continue
    # Skip if already sent
    already_sent = env['mail.mail'].search([
        ('email_to', '=', applicant.email_from),
        ('model', '=', 'hr.applicant'),
        ('res_id', '=', applicant.id),
        ('state', 'in', ['sent', 'outgoing'])
    ], limit=1)
    if already_sent:
        continue
    # Prepare message
    interview_datetime = applicant.create_date
    subject = "Interview for %s" % (applicant.job_id.name or 'your application')
    body = """
<p>Hello %s,</p>
<p>We'd like to schedule an interview for the position <b>%s</b>.</p>
<p><b>Interview Date & Time:</b> %s</p>
<p>Please reply to this email with your availability.</p>
<p>Best regards,<br/>HR Team</p>
    """ % (applicant.partner_name or 'Candidate', applicant.job_id.name or '', interview_datetime)
    # Create mail record
    mail_vals = {
        'subject': subject,
        'body_html': body,
        'email_to': applicant.email_from,
        'email_from': 'innosoultest@gmail.com',
        'reply_to': 'innosoultest@gmail.com',
        'model': 'hr.applicant',
        'res_id': applicant.id
    }
    mail = env['mail.mail'].create(mail_vals)
    # ✅ Force correct mail server (safe way in server actions)
    mail_server = env['ir.mail_server'].search([
        ('smtp_user', '=', 'innosoultest@gmail.com')
    ], limit=1)
    if mail_server:
        mail.write({'mail_server_id': mail_server.id})
    # Send email
    mail.sudo().send()
    # Move candidate to Interview Scheduled stage
    interview_stage = env['hr.recruitment.stage'].search([
        ('name', '=', 'Interview Scheduled')
    ], limit=1)
    if interview_stage:
        applicant.write({'stage_id': interview_stage.id})
 