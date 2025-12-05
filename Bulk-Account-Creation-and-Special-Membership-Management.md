# Bulk Account Creation and Special Membership Management

This guide describes the process for creating user accounts in bulk and managing their special membership access.

## Overview

The account management process consists of two main operations:

1. **Creating bulk user accounts** with randomly generated passwords
2. **Managing special membership access** for existing users

## Creating User Accounts in Bulk

### Command: `createaccount`

Creates new active user accounts with randomly generated passwords. **No email is sent to users.**

### Usage

**With Docker:**
```bash
docker-compose exec <your_image_name> python manage.py createaccount email1@example.com email2@example.com email3@example.com
```

**With Pipenv:**
```bash
ENV=test pipenv run ./manage.py createaccount email1@example.com email2@example.com email3@example.com
```

### Options

- `emails` (required): Space-separated list of email addresses
- `--plan` (optional): Assign a specific plan to the users (defaults to `plan-basic`)

### Available Plans

- `plan-basic` - Basic user plan (default)
- `plan-educational` - Educational institution plan
- `plan-researcher` - Researcher plan
- `request-plan-educational` - Educational plan request status
- `request-plan-researcher` - Researcher plan request status
- `NoRedaction` - No redaction access

### Example with Plan

```bash
docker-compose exec <your_image_name> python manage.py createaccount user1@university.edu user2@university.edu --plan plan-educational
```

### Account Creation Process

1. The command validates each email address
2. Generates a secure 16-character random password
3. Prompts for confirmation before creating each user
4. Creates username from the email prefix (before @)
5. Assigns the specified plan as a user group
6. Generates a unique profile UID with format: `local-{first_2_chars}-{4_random_chars}`
7. Outputs a tab-separated list of created accounts:

```
username    email                password          profile_uid        status
john        john@example.com     xY9k-2$pL4mN8qRt  local-jo-aB3c      new
```

### Important Notes

- **Save the output** - passwords are only shown once and are not emailed
- Usernames are derived from email prefixes and must be unique
- Users are created as active by default
- If a username already exists, creation is skipped

---

## Managing Special Memberships

### Command: `updatespecialmembership`

Subscribe existing users to special membership datasets or clear their existing memberships.

### Usage

**With Docker:**
```bash
docker-compose exec <your_image_name> python manage.py updatespecialmembership email1@example.com email2@example.com --sm 1 2 3
```

**With Pipenv:**
```bash
ENV=test pipenv run ./manage.py updatespecialmembership email1@example.com email2@example.com --sm 1 2 3
```

### Options

- `emails` (required): Space-separated list of email addresses
- `--sm` (optional): Special membership access IDs to assign (space-separated integers)
- `--noprompt`: Skip confirmation prompts (run non-interactively)
- `--replace`: Replace existing special memberships instead of adding to them

### Common Operations

#### Add Special Memberships to Users

Add membership IDs 1, 2, and 3 to specified users:

```bash
python manage.py updatespecialmembership user1@example.com user2@example.com --sm 1 2 3
```

#### Replace All Special Memberships

Replace existing memberships with new ones:

```bash
python manage.py updatespecialmembership user1@example.com --sm 5 6 --replace
```

#### Clear All Special Memberships

Remove all special memberships from users:

```bash
python manage.py addspecialmembership user1@example.com user2@example.com --replace
```

#### Non-Interactive Mode

Run without confirmation prompts (useful for scripts):

```bash
python manage.py addspecialmembership user1@example.com --sm 1 2 --noprompt
```

### Process Details

1. Command validates and displays operation parameters
2. Retrieves special membership datasets by ID
3. Prompts for confirmation (unless `--noprompt` is used)
4. For each user:
   - Retrieves or creates UserBitmap
   - Displays current bitmap and terms acceptance date
   - If `--replace`: clears existing subscriptions first
   - Adds specified special memberships
   - Displays updated bitmap
5. Shows completion summary

### Understanding User Bitmaps

The command displays the user's bitmap representation, which encodes their access permissions:
- Shows bitmap **if terms of use are accepted**
- Displays terms acceptance date
- Shows updated bitmap after changes

### Error Handling

- Skips users that don't exist (with warning message)
- Validates special membership IDs exist
- Individual user confirmations allow selective processing

---

## Workflow Example

### Complete New User Setup

1. **Create accounts:**
   ```bash
   python manage.py createaccount student1@uni.edu student2@uni.edu --plan plan-educational
   ```

2. **Save credentials** from the output

3. **Add special memberships:**
   ```bash
   python manage.py addspecialmembership student1@uni.edu student2@uni.edu --sm 10 15 20
   ```

### Batch Updates

For scripted/automated operations:

```bash
python manage.py addspecialmembership user1@example.com user2@example.com user3@example.com --sm 5 8 12 --noprompt --replace
```

---

## Best Practices

- **Always save the createaccount output** - passwords cannot be recovered
- **Test with single users first** before bulk operations
- **Use `--noprompt` carefully** - ensure you've verified parameters
- **Document special membership IDs** - maintain a reference of what each ID represents
- **Verify user existence** before running addspecialmembership
- **Use `--replace` cautiously** - it clears existing memberships first