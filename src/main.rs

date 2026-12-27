#![windows_subsystem = "windows"]

use arboard::Clipboard;
use auto_launch::AutoLaunchBuilder;
use regex::Regex;
use std::env;
use std::thread;
use std::time::Duration;

fn setup_autostart() {
    if let Ok(exe_path) = env::current_exe() {
        if let Some(path_str) = exe_path.to_str() {
            if let Ok(auto) = AutoLaunchBuilder::new()
                .set_app_name("ClipClean")
                .set_app_path(path_str)
                .build()
            {
                let _ = auto.enable();
            }
        }
    }
}

fn clean_text(raw: &str, url_tracker_re: &Regex, pdf_newline_re: &Regex, multi_space_re: &Regex) -> String {
    let trimmed = raw.trim();

    if (trimmed.starts_with("http://") || trimmed.starts_with("https://")) && !trimmed.contains('\n') && !trimmed.contains(' ') {
        let cleaned_url = url_tracker_re.replace_all(trimmed, "");
        return cleaned_url.trim_end_matches(&['?', '&'][..]).to_string();
    }

    let normalized = raw.replace("\r\n", "\n");
    let joined_lines = pdf_newline_re.replace_all(&normalized, "$1 $2");
    let clean_spaces = multi_space_re.replace_all(&joined_lines, " ");

    clean_spaces.trim().to_string()
}

fn main() {
    setup_autostart();

    let mut clipboard = match Clipboard::new() {
        Ok(cb) => cb,
        Err(_) => return,
    };

    let url_tracker_re = Regex::new(r"([?&](utm_[^&]+|fbclid=[^&]+|gclid=[^&]+|igsh=[^&]+|si=[^&]+))").unwrap();
    let pdf_newline_re = Regex::new(r"([^\n])\n([^\n])").unwrap();
    let multi_space_re = Regex::new(r" {2,}").unwrap();

    let mut last_processed = String::new();

    loop {
        if let Ok(current_text) = clipboard.get_text() {
            if !current_text.is_empty() && current_text != last_processed {
                let cleaned = clean_text(&current_text, &url_tracker_re, &pdf_newline_re, &multi_space_re);

                if cleaned != current_text {
                    last_processed = cleaned.clone();
                    let _ = clipboard.set_text(cleaned);
                } else {
                    last_processed = current_text;
                }
            }
        }

        thread::sleep(Duration::from_millis(250));
    }
}
