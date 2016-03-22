Check [www.circl.directory] for CIRCL description.

# Coding guidelines

## Basic rules

Inspired by https://github.com/bbatsov/ruby-style-guide

* Max ligne length: 100 char
* Use UTF-8 as the source file encoding
* Use two spaces per indentation level (aka soft tabs). No hard tabs
* Use Unix-style line endings. (*BSD/Solaris/Linux/OS X users are covered by default, Windows users have to be extra careful.) 
* Don't use `;` to separate statements and expressions. As a corollary - use one expression per line
* No spaces after `(, [` or before `], )`
* No space after `!`
* No space inside range literals
* Indent `when` as deep as `case`. This is the style established in both "The Ruby Programming Language" and "Programming Ruby"
* Use empty lines between method definitions and also to break up methods into logical paragraphs internally
* Use spaces around the = operator when assigning default values to method parameters
* Align the parameters of a method call if they span more than one line. When aligning parameters is not appropriate due to line-length constraints, single indent for the lines after the first is also acceptable

  ```Ruby
  # starting point (line is too long)
  def send_mail(source)
    Mailer.deliver(to: 'bob@example.com', from: 'us@example.com', subject: 'Important message', body: source.text)
  end

  # bad (double indent)
  def send_mail(source)
    Mailer.deliver(
        to: 'bob@example.com',
        from: 'us@example.com',
        subject: 'Important message',
        body: source.text)
  end

  # good
  def send_mail(source)
    Mailer.deliver(to: 'bob@example.com',
                   from: 'us@example.com',
                   subject: 'Important message',
                   body: source.text)
  end

  # good (normal indent)
  def send_mail(source)
    Mailer.deliver(
      to: 'bob@example.com',
      from: 'us@example.com',
      subject: 'Important message',
      body: source.text
    )
  end
  ```

## Translations

CIRCL base language is english.
It is currently translated in french.

The translation string is a scope which should match the following pattern:
    
    model.views      <- to store the view keys
    model.views.page <- if theres is a lot a views, page scope can be added 
    model.errors     <- errors explanations 
    model.notices    <- notices explanations
    model.mail       <- mail related strings
    model.resque     <- background tasks related strings

## UI

### Panels

todo

### In app documentation

todo 

## Documenting code (comments)