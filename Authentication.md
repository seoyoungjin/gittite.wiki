```rust
pub fn fetch(&mut self) -> Result<()> {
    self.show()?;
    if need_username_password(&self.repo.borrow())? {
        let cred = extract_username_password(&self.repo.borrow())
            .unwrap_or_else(|_| {
                BasicAuthCredential::new(None, None)
            });
        if cred.is_complete() {
            self.fetch_all(Some(cred));
        } else {
            self.input_cred.set_cred(cred);
            self.input_cred.show()?;
        }
    } else {
        self.fetch_all(None);
    }

    Ok(())
}
```