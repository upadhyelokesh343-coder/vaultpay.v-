import React from 'react';
import { ExternalLink, Send } from 'lucide-react';
import { useLanguage } from '../i18n/LanguageContext';

export const TELEGRAM_CHANNEL_HANDLE = '@vaultpay_dragon';
export const TELEGRAM_CHANNEL_URL = 'https://t.me/vaultpay_dragon';

interface TelegramSupportLinkProps {
  isStandalone?: boolean;
  variant?: 'card' | 'button' | 'header' | 'inline';
  className?: string;
}

export const TelegramSupportLink: React.FC<TelegramSupportLinkProps> = ({
  isStandalone = false,
  variant = 'card',
  className = '',
}) => {
  const { t } = useLanguage();
  const linkProps = isStandalone
    ? { target: '_self' as const }
    : { target: '_blank' as const, rel: 'noopener noreferrer' };

  if (variant === 'header') {
    return (
      <a
        href={TELEGRAM_CHANNEL_URL}
        {...linkProps}
        aria-label={`${t.telegramSupportTitle} ${TELEGRAM_CHANNEL_HANDLE}`}
        className={`inline-flex items-center gap-1 rounded-lg border border-sky-400/40 bg-sky-500/20 px-2 py-1 text-[10px] font-bold text-sky-200 transition-colors hover:bg-sky-500/30 active:scale-[0.97] ${className}`}
      >
        <Send className="h-3 w-3 shrink-0 text-sky-300" />
        <span>Telegram</span>
      </a>
    );
  }

  if (variant === 'inline') {
    return (
      <a
        href={TELEGRAM_CHANNEL_URL}
        {...linkProps}
        className={`inline-flex items-center justify-center gap-1.5 rounded-xl border border-sky-400/35 bg-sky-500/15 px-3.5 py-2 text-xs font-bold text-sky-200 transition-colors hover:border-sky-400/60 hover:bg-sky-500/25 active:scale-[0.98] ${className}`}
      >
        <Send className="h-3.5 w-3.5 shrink-0 text-sky-300" />
        <span>Telegram Support · {TELEGRAM_CHANNEL_HANDLE}</span>
        <ExternalLink className="h-3 w-3 shrink-0 opacity-80" />
      </a>
    );
  }

  if (variant === 'button') {
    return (
      <a
        href={TELEGRAM_CHANNEL_URL}
        {...linkProps}
        className={`flex h-12 w-full items-center justify-center gap-2 rounded-2xl border border-sky-400/40 bg-sky-500/15 px-5 text-sm font-bold text-sky-200 transition-colors hover:border-sky-400/70 hover:bg-sky-500/25 active:scale-[0.98] ${className}`}
      >
        <Send className="h-4 w-4 shrink-0 text-sky-300" />
        <span>Telegram Support ({TELEGRAM_CHANNEL_HANDLE})</span>
        <ExternalLink className="h-3.5 w-3.5 shrink-0 opacity-80" />
      </a>
    );
  }

  return (
    <a
      href={TELEGRAM_CHANNEL_URL}
      {...linkProps}
      className={`flex w-full items-center justify-between gap-3 rounded-2xl border border-sky-400/35 bg-gradient-to-r from-[#0F233A] to-[#0E192E] p-3.5 text-left transition-colors hover:border-sky-400/65 active:scale-[0.99] ${className}`}
    >
      <div className="flex min-w-0 items-center gap-3">
        <div className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl border border-sky-400/40 bg-sky-500/20 text-sky-300">
          <Send className="h-4 w-4" />
        </div>
        <div className="min-w-0">
          <p className="truncate text-xs font-bold text-white">
            {t.telegramSupportTitle}
          </p>
          <p className="truncate font-mono text-[11px] font-semibold text-sky-300">
            {TELEGRAM_CHANNEL_HANDLE}
          </p>
        </div>
      </div>

      <span className="inline-flex shrink-0 items-center gap-1 rounded-xl bg-[#229ED9] px-3 py-1.5 text-[11px] font-bold text-white shadow-sm">
        <span>{t.telegramOpenBtn}</span>
        <ExternalLink className="h-3 w-3" />
      </span>
    </a>
  );
};
