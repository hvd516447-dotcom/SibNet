package com.v2ray.ang.ui.mobile.main.component

import androidx.compose.animation.core.animateDpAsState
import androidx.compose.animation.core.animateFloatAsState
import androidx.compose.animation.core.tween
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.WindowInsets
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.navigationBars
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.windowInsetsPadding
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.v2ray.ang.ui.mobile.main.MainAction

private val SibGreen = Color(0xFF9BE15D)
private val SibTrackOff = Color(0xFF292D2B)
private val SibTrackOn = Color(0xFF263B28)

/**
 * SIB • NET custom connection control.
 * Keeps the original MainBottomBar API and MainAction wiring so the existing
 * V2Ray/Xray service remains responsible for actually connecting.
 */
@Composable
fun MainBottomBar(
    displayText: String,
    isRunning: Boolean,
    isDarkTheme: Boolean,
    onAction: (MainAction) -> Unit,
    modifier: Modifier = Modifier
) {
    val knobOffset by animateFloatAsState(
        targetValue = if (isRunning) 1f else 0f,
        animationSpec = tween(durationMillis = 260),
        label = "sib_connect_switch"
    )
    val trackColor by androidx.compose.animation.animateColorAsState(
        targetValue = if (isRunning) SibTrackOn
        else if (isDarkTheme) SibTrackOff else Color(0xFFE5E8E5),
        animationSpec = tween(durationMillis = 260),
        label = "sib_connect_track"
    )
    val knobColor = if (isRunning) SibGreen else Color(0xFFF4F6F3)
    val statusColor = if (isRunning) SibGreen
    else MaterialTheme.colorScheme.onSurfaceVariant

    Box(
        modifier = modifier
            .fillMaxWidth()
            .windowInsetsPadding(WindowInsets.navigationBars)
            .padding(start = 18.dp, end = 18.dp, top = 10.dp, bottom = 16.dp),
        contentAlignment = Alignment.Center
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .clip(RoundedCornerShape(28.dp))
                .background(MaterialTheme.colorScheme.surfaceContainerHigh)
                .padding(horizontal = 16.dp, vertical = 13.dp),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            androidx.compose.foundation.layout.Column(
                modifier = Modifier.weight(1f).padding(end = 12.dp),
                verticalArrangement = Arrangement.Center
            ) {
                Text(
                    text = if (isRunning) "SIB • NET CONNECTED" else "SIB • NET READY",
                    color = statusColor,
                    fontSize = 11.sp,
                    fontWeight = FontWeight.Bold,
                    letterSpacing = 1.1.sp,
                    maxLines = 1,
                    overflow = TextOverflow.Ellipsis
                )
                Text(
                    text = displayText,
                    color = MaterialTheme.colorScheme.onSurface,
                    fontSize = 13.sp,
                    maxLines = 2,
                    overflow = TextOverflow.Ellipsis,
                    modifier = Modifier.padding(top = 3.dp)
                )
            }

            // A distinctive iOS-inspired sliding control, not a copied app asset.
            BoxWithConstraints(
                modifier = Modifier
                    .width(112.dp)
                    .height(54.dp)
                    .clip(CircleShape)
                    .background(trackColor)
                    .clickable {
                        onAction(MainAction.ToggleService)
                    }
                    .semantics {
                        contentDescription =
                            if (isRunning) "Disconnect SIB NET" else "Connect SIB NET"
                    }
                    .padding(4.dp)
            ) {
                val maxTravel = maxWidth - 46.dp
                val knobX by animateDpAsState(
                    targetValue = maxTravel * knobOffset,
                    animationSpec = tween(durationMillis = 260),
                    label = "sib_knob_position"
                )
                Box(
                    modifier = Modifier
                        .align(Alignment.CenterStart)
                        .padding(start = knobX)
                        .size(46.dp)
                        .clip(CircleShape)
                        .background(knobColor),
                    contentAlignment = Alignment.Center
                ) {
                    Text(
                        text = if (isRunning) "Ⅱ" else "›",
                        color = Color(0xFF172018),
                        fontSize = if (isRunning) 19.sp else 28.sp,
                        fontWeight = FontWeight.Bold
                    )
                }
            }
        }
    }
}
